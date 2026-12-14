# 连接与登录

本文档说明如何从操作端登录 BMC、Debian 客体机以及打开 BMC 网页界面。示例操作端为 Windows PowerShell；端口使用热实验默认映射（2280、2281、2480）。若使用 `compose.integration.yaml`（2260、2261、2460）或 `compose.replay.yaml`（2270、2271、2470），请替换为实际映射端口。

## 终端位置对照

| 提示符示例 | 所在环境 | 常用操作 |
|---|---|---|
| `PS C:\lab>` | Windows 本机 | SSH 连接、建立本地端口转发隧道、运行本机实验脚本 |
| `labuser@lab-server:~$` | Linux 宿主 | 查看 Docker 容器状态与日志 |
| `root@witherspoon:~#` | OpenBMC | 查询 D-Bus / systemd 状态、执行开关机 |
| `moebius@virtual-host:~$` | Debian 客体 | 查看客体系统状态、运行负载或应用 |

通过 SSH 登录后，当前窗口的命令均在远端执行。输入 `exit` 返回上一级；需要同时保持多个会话时，在 Windows Terminal 中新开标签页。代码块顶部标注的 `powershell` 或 `bash` 为语法标识，不要把它们当作命令输入远端终端。

## 本机环境变量准备

在 Windows PowerShell 中设置宿主地址、用户名、客体用户名及私钥路径：

```powershell
$env:LAB_SERVER = Read-Host 'Linux 宿主地址'
$env:LAB_USER = Read-Host 'Linux 宿主 SSH 用户名'
$env:LAB_GUEST_USER = Read-Host 'Debian 客体用户名'
$env:LAB_KEY = "$env:USERPROFILE\.ssh\id_ed25519"
```

变量仅在当前标签页有效；新开标签页需重新设置或直接替换为字面值。本机公钥需提前配置到 Linux 宿主和 Debian 客体，私钥保留在本机。首次连接时核对服务端指纹；若指纹变化，先核实容器实例再处理，不要直接清空 `known_hosts`。

## 登录 BMC

在 Windows PowerShell 执行：

```powershell
ssh -J "$env:LAB_USER@$env:LAB_SERVER" -p 2280 root@127.0.0.1
```

输入 BMC 实验账户密码后进入 `root@witherspoon:~#`。查询 BMC 就绪状态：

```bash
busctl get-property xyz.openbmc_project.State.BMC /xyz/openbmc_project/state/bmc0 xyz.openbmc_project.State.BMC CurrentBMCState
```

查询主机实际电源反馈（`pgood`）：

```bash
busctl get-property org.openbmc.control.Power /org/openbmc/control/power0 org.openbmc.control.Power pgood
```

返回结尾为 `.Ready"` 表示 BMC 就绪；`pgood` 为 `i 1` 表示主机正在供电，`i 0` 表示主机已断电。主机关机时 BMC 保持运行。主机开机与风扇控制器装载步骤见 [FAN-POLICY.md](FAN-POLICY.md) 与 [REAL-LOAD.md](REAL-LOAD.md)。

## 登录 Debian 客体

确认客体已开机后，在新的 Windows PowerShell 标签页重新设置环境变量并执行：

```powershell
ssh -J "$env:LAB_USER@$env:LAB_SERVER" -p 2281 -i $env:LAB_KEY "$env:LAB_GUEST_USER@127.0.0.1"
```

登录后检查系统状态：

```bash
hostname
systemctl is-system-running
uptime
```

登录横幅中的 Debian 免责声明属正常输出。输入 `exit` 仅断开 SSH，不会关闭客体机。

## 打开 BMC 网页

在运行浏览器的 Windows 本机另开一个 PowerShell 标签页（不要在 Debian 或 BMC 中执行），设置 `LAB_USER` 和 `LAB_SERVER` 后建立端口转发：

```powershell
ssh -N -o ExitOnForwardFailure=yes -L 8443:127.0.0.1:2480 "$env:LAB_USER@$env:LAB_SERVER"
```

命令阻塞等待属正常现象，保持该标签页开启。在浏览器访问 `https://127.0.0.1:8443`，确认实验地址后通过自签证书提示，使用 BMC 账户登录。

`-L` 参数左侧端口监听在执行 `ssh` 的机器上，因此必须在运行浏览器的本机执行。结束访问时在隧道标签页按 `Ctrl+C`；若本机 8443 已被占用，可改为 `-L 8444:127.0.0.1:2480` 并访问 `https://127.0.0.1:8444`。

若页面提示未找到登录前端（no login UI），参考 [WEBUI.md](WEBUI.md) 将 Web UI 装载到 BMC 内存。

## 常见密码提示排查

| 现象 | 含义与处理 |
|---|---|
| 输入密码时屏幕无回显 | SSH 隐藏输入，输完直接按回车 |
| `Enter passphrase for key ...` | 本机 SSH 私钥的解密口令 |
| `root@127.0.0.1's password:` | BMC 登录密码，核对端口是否为 BMC SSH 端口（如 2280） |
| 登录 Debian 客体时提示输入密码 | 检查 `LAB_GUEST_USER`、客体公钥及 `$env:LAB_KEY` 路径，不要填入 BMC 密码 |
| 在远端终端运行隧道命令后反复索要宿主密码 | 按 `Ctrl+C` 终止，回到 Windows 本机 PowerShell 执行隧道命令 |

排查连接问题时记录完整命令、当前所在提示符与报错原文，不要将密码或私钥内容写入日志。
