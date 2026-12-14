# Web UI 构建与装载

`bmcweb` 提供 HTTPS 与 Redfish 服务，`webui-vue` 提供浏览器图形界面。Witherspoon 默认构建通过 `phosphor-no-webui` 禁用了前端包，因此 HTTPS 端口可达不代表固件内置登录页。本文档说明如何单独构建前端并在运行期将其挂载到 BMC 内存。

## 构建前端

在 OpenBMC 构建容器中运行 `scripts/build-webui.sh`。要求 `/work/openbmc` 检出至脚本锁定的提交 `05f7a3f2eddb94263a03c5e601452f0d4ec5c87b`。脚本直接编译 `webui-vue` 包，不修改运行中的固件或 flash；首次构建会编译 Node.js 等宿主工具，耗时较长，后续复用构建缓存即可。

构建产物输出至 `/work/artifacts/webui/build-XXXXXXXX/webui-www.tar.gz`，同目录附带 `SHA256SUMS`。将归档与校验值复制到操作端并保存在仓库外。首页文件可为 `index.html`、`index.html.gz` 或 `index.<hash>.html.gz`。

## 装载到运行 BMC

操作端需安装 Python 3 与 `paramiko`，并在 `known_hosts` 中记录宿主 SSH 公钥。本机私钥不复制到 BMC。在操作端按实际环境设置 `LAB_SERVER`、`LAB_USER`、`LAB_BMC_PIN`（不带冒号的 MD5 十六进制指纹）、`LAB_WEBUI_ARCHIVE` 与 `LAB_WEBUI_SHA256`，在仓库根目录执行：

```powershell
python scripts/stage-webui.py `
  --server $env:LAB_SERVER `
  --user $env:LAB_USER `
  --port 2280 `
  --fingerprint $env:LAB_BMC_PIN `
  --archive $env:LAB_WEBUI_ARCHIVE `
  --sha256 $env:LAB_WEBUI_SHA256
```

脚本交互提示输入 BMC 密码，也可通过 `--password-file` 读取受保护的本地密码文件（不要放入仓库）。装载行为如下：

1. 校验归档 SHA256，拒绝路径穿越、非普通文件/目录项、重复条目、单文件超过 16 MiB 或解包总量超过 32 MiB 的归档。
2. 在 `/tmp/virtual-webui-XXXXXXXX/www` 复制原 `/usr/share/www` 并写入前端文件，不改写原只读目录。
3. 写入 `/run/systemd/system/bmcweb.service.d/virtual-webui.conf`，使用 `BindReadOnlyPaths` 将临时目录映射到 `/usr/share/www`。
4. 执行 `systemctl daemon-reload` 并重启 `bmcweb.service`。HTTPS / Redfish 短暂断开，BMC 与 Debian 主机不重启。

幂等与冲突保护：

- 若相同前端已装载且 `bmcweb.service` 进程命名空间中文件一致，脚本输出 `Frontend already active; no restart` 并退出，不重启服务。
- 若发现不同版本前端或未知的覆写配置，脚本停止且不做修改。
- 若命令执行超时，先检查服务状态和 HTTPS 响应，不要盲目重复执行。

## BMC 重启后

`/tmp` 与 `/run` 中的部署随 BMC 重启清空。BMC 恢复 SSH 后重新运行同一条 `stage-webui.py` 命令即可；Web UI 装载与风扇控制器装载相互独立，无需为加载网页启动 CPU 负载实验。

## 访问与验收

在操作端建立本地端口转发隧道（宿主端口按实际部署替换）：

```powershell
ssh -N -o ExitOnForwardFailure=yes -L 8443:127.0.0.1:2480 "$env:LAB_USER@$env:LAB_SERVER"
```

在 Linux 宿主侧可直接验证 HTML 响应头：

```bash
curl -ksS --compressed -H 'Accept: text/html' -D - https://127.0.0.1:2480/
```

验收项包括首页返回 HTTP 200、引用的 JS/CSS 资源返回 HTTP 200，以及在浏览器打开 `https://127.0.0.1:8443` 使用 BMC 账户正常登录。

## 回退

确认 `/run/systemd/system/bmcweb.service.d/virtual-webui.conf` 为本脚本生成后，删除或移走该文件并重载重启 `bmcweb`（不要删除整个 `.d` 目录或其他服务文件）：

```bash
rm /run/systemd/system/bmcweb.service.d/virtual-webui.conf
systemctl daemon-reload
systemctl restart bmcweb.service
```

回退仅撤下图形前端，不影响 Redfish 与其他固件功能。
