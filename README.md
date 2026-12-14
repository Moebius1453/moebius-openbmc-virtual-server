# OpenBMC 虚拟整机实验台

基于 Docker 与 KVM 的虚拟服务器实验环境。单个容器内运行一台 AST2500 Witherspoon OpenBMC（QEMU）和一台 Debian x86 客体机（QEMU/KVM），由管理器连接两者的电源、GPIO、ACPI 关机和热反馈链路，用于学习与验证 OpenBMC 服务、D-Bus、Redfish、传感器驱动及风扇控制。

## 整体结构

```mermaid
flowchart LR
    operator["使用者"]
    sampler["本机 CPU 采样转发"]
    subgraph server [Linux / KVM 宿主]
        subgraph lab [虚拟整机容器]
            bmc["OpenBMC / Witherspoon<br/>服务、D-Bus、Redfish"]
            devices["QEMU 虚拟硬件<br/>GPIO、温度芯片、风扇控制器"]
            manager["整机管理器<br/>电源联动与实际状态反馈"]
            guest["Debian 主机<br/>x86 QEMU / KVM"]
            model["热模型<br/>发热、散热、转速惯性"]
            bmc -->|驱动控制| devices
            devices -->|硬件反馈| bmc
            devices -->|GPIO 输出| manager
            manager -->|PowerGood 反馈| devices
            manager -->|启动与 ACPI 请求| guest
            guest -->|实际运行状态| manager
            devices -->|目标转速| model
            model -->|温度与实际测速| devices
        end
    end
    operator -->|SSH / Web / Redfish| bmc
    guest -->|实际 CPU 使用率| sampler
    sampler -->|负载样本| model
```

### 电源联动

- 开机：OpenBMC 按原生电源流程置位 `gpioD1`，`src/lab_manager.py` 检测到输出后启动 x86 Debian 虚拟机，并在 QEMU 运行就绪后将 `gpioD2`（PowerGood）置位反馈给 BMC。
- 关机：BMC 关机流程置位 `gpioD3`，管理器向客体发送 ACPI `system_powerdown`。Debian 卸载文件系统并退出后，`gpioD2` 归零、机箱状态转为 Off，并置位 `gpioD4` 完成收尾。
- 独立运行：主机关机时 BMC 继续运行；BMC 独立重启时，运行中的 Debian 主机保持运行，管理器在 BMC 恢复后自动重连设备。

### 温度与风扇反馈

启用 `LAB_THERMAL=1` 后，本机采样脚本通过 SSH 读取 Debian `/proc/stat`，将 CPU 利用率写入宿主 `state/thermal-load.json`。`src/thermal_bridge.py` 调用 `src/thermal_model.py` 计算温度和带惯性的实际风扇转速，经 QMP 写入 QEMU 虚拟 `TMP105` 温度器件和 `MAX31785` 风扇测速接口。OpenBMC 通过 Linux hwmon 读取温度，并由适配后的 `phosphor-fan-control` 调整目标转速，形成闭环：

```text
CPU 负载上升 -> 发热增加 -> 温度升高 -> BMC 提高目标转速
     ^                                        |
     |                                        v
负载撤回降温 <- 散热增强 <- 实际测速随惯性上升
```

## 文档导航

基础环境要求为 Linux 宿主、Docker（Compose v2）与 KVM。容器默认资源配额为 4 CPU、6 GiB 内存，管理端口仅绑定宿主 `127.0.0.1`，远程访问通过 SSH 隧道完成。

| 目标 | 文档或命令 |
|---|---|
| 登录 BMC、Debian 客体和浏览器界面 | [ACCESS.md](ACCESS.md) |
| 准备独立 flash、客体磁盘并启动整机实例 | [REPLAY.md](REPLAY.md) |
| 构建并向运行中的 BMC 内存装载 Web UI | [WEBUI.md](WEBUI.md) |
| 了解热模型公式、器件接口与重置行为 | [THERMAL.md](THERMAL.md) |
| 构建并装载适配 x86 的风扇控制策略 | [FAN-POLICY.md](FAN-POLICY.md) |
| 采样真实 CPU 负载并运行三阶段实验 | [REAL-LOAD.md](REAL-LOAD.md) |
| 查看完整热循环实验 CLI 参数 | `python scripts/run-thermal-cycle.py --help` |

## 仓库结构

| 目录或文件 | 用途 |
|---|---|
| `src/lab_manager.py` | 整机生命周期管理、QMP GPIO 电源桥与复位恢复 |
| `src/thermal_model.py` | 发热、散热与一阶风扇转速惯性模型 |
| `src/thermal_bridge.py` | 热模型与 QEMU `MAX31785`/`TMP105` 器件桥接 |
| `patches/qemu/` | `MAX31785` RPM 模式、状态字节与外部测速反馈补丁 |
| `patches/openbmc/` | OpenBMC 构建适配补丁 |
| `config/` | 固件来源、单测速风扇监控配置与 BMC systemd 单元 |
| `scripts/` | 构建、适配、Web UI 装载、CPU 采样与实验脚本 |
| `tests/` | 生命周期、适配安装、客体输入与热模型单元测试 |
| `Dockerfile*`、`compose*.yaml` | 构建阶段、集成镜像、热实验镜像与运行编排 |

## 许可证

本项目原创代码采用 [MIT License](LICENSE)。OpenBMC、QEMU 及其他第三方组件遵循各自许可证。
