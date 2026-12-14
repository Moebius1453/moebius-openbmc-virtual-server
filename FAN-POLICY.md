# x86 风扇控制策略构建与装载

默认 Witherspoon 风扇控制策略以 POWER 处理器的 `OccActive=true` 作为温控调速前提，在 x86 客体机上该属性始终为 `false`，导致风扇维持固定默认转速。本流程将该前提替换为真实 `pgood == 1`，构建独立二进制并在运行期装载到 BMC 内存盘，不改写原始固件分区与原版程序。

## 策略修改与构建

1. 生成适配策略：`scripts/prepare-x86-fan-policy.py` 读取原 `events.yaml`，仅将 `occ_active_speed_changes` 段内的两个 `OccActive=true` 条件替换为 `org.openbmc.control.Power` 的 `pgood == 1`（段名改为 `virtual_x86_powered_speed_changes`），其余事件与转速表保持不变。脚本不伪造或写入任何 OCC 属性。
2. 编译控制器：`scripts/build-x86-fan-control.sh` 在既有 OpenBMC 构建容器内备份原 `events.yaml`、写入适配策略并触发 `phosphor-fan` 增量编译，退出时自动恢复原输入文件。产物输出至 `FAN_OUTPUT_DIR`（默认 `/work/artifacts/fan-x86/build-XXXXXXXX/`），包含 `phosphor-fan-control` 与 `SHA256SUMS`。

在构建容器外使用前，建议先对产物执行 `strip` 并核对文件大小。未 strip 的二进制体积可达二十余 MiB，超出小容量 BMC 持久可写分区空间，不可直接写入持久分区。

## 内存装载与运行要求

运行期控制器统一存放在 BMC `/tmp` 内存盘，systemd 覆写放在 `/run/systemd/system/phosphor-fan-control@0.service.d/virtual-x86-managed.conf`：

```ini
[Service]
ExecStart=
ExecStart=/tmp/fan-x86-<sha256> --control
```

装载与切换由 `scripts/load-x86-fan-controller.sh` 完成，约束如下：

- 必须满足 BMC 处于 `Ready` 状态且主机已断电（`pgood` 为 `i 0`）。
- 仅接受位于 `/tmp/` 下的程序路径，并校验其 SHA256 与预期一致。
- 保留原供应商 unit 及 watchdog 相关配置，不触动监测服务。
- 若发现 `/run/systemd/system/phosphor-fan-control@0.service.d/virtual-x86-test.conf` 或内容不一致的现有覆写，拒绝覆盖并退出。
- 若目标覆写已生效且 `phosphor-fan-control@0.service` 正在运行同一哈希的程序，直接返回 `Controller already active; no restart`，不重启服务。

日常装载入口见 [REAL-LOAD.md](REAL-LOAD.md)：

- 通过 `scripts/run-thermal-cycle.py --mode stage --controller <二进制路径> --controller-sha256 <SHA256>` 上传校验并触发装载，或在 `--mode cycle` 中于开机前自动完成。
- 如需独立装载或配合启动等待重试，可调用 `scripts/stage-x86-fan-controller.py` 或 `scripts/wait-stage-x86-controller.py`（遇到退出码 75 时每 15 秒重试，默认最多 12 次）。

由于 `/tmp` 与 `/run` 均在内存中，BMC 重启后控制器与覆写会清空，重启恢复后重新执行一次 `stage` 即可。

## 回退

1. 正常关闭 Debian 客体机，确认 BMC 内 `pgood` 返回 `i 0`。
2. 仅删除实验覆写文件并重载原服务：

```bash
rm /run/systemd/system/phosphor-fan-control@0.service.d/virtual-x86-managed.conf
systemctl daemon-reload
systemctl restart phosphor-fan-control@0.service
```

不要删除整个 `phosphor-fan-control@0.service.d/` 目录或供应商自带的配置覆写。
