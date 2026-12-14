# 实际负载采样与统一实验入口

本机入口通过 SSH 采样 Debian 客体机的真实 CPU 利用率并发布给宿主的 `thermal_bridge`，同时组织开机前控制器装载、客体就绪等待、三阶段负载与正常关机收尾。私钥保留在操作端本机，不复制到宿主或客体。

## 准备与环境变量

- 操作端：Python 3 与 `paramiko`。
- 服务端：已启动启用 `LAB_THERMAL=1` 的热实验容器。
- 本机需已将宿主公钥写入 `known_hosts`，并记录 BMC 与客体的 SSH 指纹：
  - `LAB_BMC_PIN`：BMC SSH 公钥的不带冒号 MD5 十六进制指纹。
  - `LAB_GUEST_PIN`：Debian 客体 SSH 公钥的 `SHA256:...` 指纹（无末尾 `=`）。

在 Windows PowerShell 中按实际部署设置变量：

```powershell
$env:LAB_SERVER = '<Linux 宿主地址>'
$env:LAB_USER = '<宿主与客体 SSH 用户名>'
$env:LAB_BMC_PIN = '<BMC MD5 指纹>'
$env:LAB_GUEST_PIN = '<客体 SHA256 指纹>'
$env:LAB_KEY = "$env:USERPROFILE\.ssh\id_ed25519"
$env:LAB_STATE = '<宿主 state 目录绝对路径>'
$env:LAB_CONTROLLER_SHA256 = '<导出的 stripped 控制器 SHA256>'
```

默认使用端口 `2280`（BMC SSH）和 `2281`（客体 SSH），可通过 `--bmc-port` 和 `--guest-port` 覆盖。

## 操作模式

`scripts/run-thermal-cycle.py` 通过 `--mode` 区分三种行为（默认 `cycle`）：

| 模式 | 行为 |
|---|---|
| `check` | 校验 BMC `Ready`、`pgood` 为 `i 0` 以及 x86 控制器正在运行；不上传、不启动主机 |
| `stage` | 必须传入 `--controller` 与 `--controller-sha256`；校验并在 `/tmp` 装载控制器后退出，不启动主机 |
| `cycle` | 可选传入 `--controller` 与 `--controller-sha256` 在开机前按需装载，随后执行完整开机、三阶段负载、采样和关机收尾 |

`--output` 指定的输出文件若已存在，脚本会直接拒绝运行，每次实验需使用新文件名。

## 运行完整实验

从仓库根目录执行（如需同时装载或确保控制器就绪，附带 `--controller` 与 `--controller-sha256`）：

```powershell
python scripts/run-thermal-cycle.py `
  --server $env:LAB_SERVER `
  --user $env:LAB_USER `
  --bmc-fingerprint $env:LAB_BMC_PIN `
  --guest-fingerprint $env:LAB_GUEST_PIN `
  --key $env:LAB_KEY `
  --state $env:LAB_STATE `
  --controller ./phosphor-fan-control.stripped `
  --controller-sha256 $env:LAB_CONTROLLER_SHA256 `
  --output ./thermal-cycle.jsonl
```

脚本交互提示输入 BMC 密码，验证前置条件后触发 BMC 开机并等待 Debian `systemctl is-system-running` 返回 `running`，随后依次执行三个采样阶段：

| 阶段 | 时长 | 负载行为 |
|---|---|---|
| `idle` | 120 秒 | 空载采样，使温度与风扇进入稳态基线 |
| `load` | 120 秒 | 客体内启动两个限时 CPU 工作进程满载运行 |
| `cooldown` | 120 秒 | 终止工作进程，持续采集降温与风扇回落过程 |

输出记录中每条采样包含 `phase`、`elapsed_seconds` 与 `total_seconds`。采样结束打印 `sampling_completed`，随即触发 `obmc-host-shutdown@0.target` 并轮询确认 `pgood` 归零与机箱进入 `Off`，成功后打印 `host_off_confirmed`。若过程中出现异常也会执行同一关机收尾；出现 `shutdown_error` 或 `shutdown_not_confirmed` 时需人工排查现场，脚本不强制断电。

温度、目标转速与实际测速记录在容器标准输出的 `thermal_sample` 日志中。

## 仅采样转发

在不触发开关机的情况下单独采样当前运行中客体的 CPU 利用率（`--samples` 范围 1 至 600，默认 120）：

```powershell
python scripts/forward-guest-load.py `
  --server $env:LAB_SERVER `
  --user $env:LAB_USER `
  --guest-port 2281 `
  --guest-fingerprint $env:LAB_GUEST_PIN `
  --key $env:LAB_KEY `
  --state $env:LAB_STATE `
  --samples 120
```

传入 `--cpu-cycle` 可直接运行 360 秒三阶段负载与采样。

脚本在写盘前会备份原有 `thermal-load.json`，并在 Linux 宿主端生成 `received_at` 后通过 `os.replace` 原子替换 `thermal-load.json`，避免 Windows 与宿主时钟偏差影响过期判断。若宿主在 5 秒内未收到新样本，热桥自动切换为 `stale-guest-conservative` 并将负载按 `1.0` 保守处理。

## 典型闭环行为

完整三阶段实验中，客体 CPU 平均利用率分别约为 0.17%（`idle`）、99.99%（`load`）和 0.18%（`cooldown`）。升载升温后 BMC 目标转速从约 5000 RPM 提高至 7200 RPM，实际测速按一阶惯性跟随上升；撤载后温度回落至约 36.5 摄氏度，目标转速回落至约 6600 RPM，最后经 ACPI 正常关机并确认机箱状态为 `Off`。
