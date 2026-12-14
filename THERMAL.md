# Thermal Model and Feedback Architecture

When `LAB_THERMAL=1` is set in the runtime container (`Dockerfile.thermal-runtime`), `src/lab_manager.py` runs `src/thermal_bridge.py` alongside the GPIO power bridge to connect guest CPU utilization, virtual temperature sensors, and fan tachometers into a closed feedback loop.

## Overview

The loop spans three layers:

1. Guest load sampling: `scripts/forward-guest-load.py` reads `/proc/stat` from the Debian guest over SSH and atomically updates `/lab/state/thermal-load.json`.
2. Physical model and QEMU bridge: `src/thermal_bridge.py` steps `src/thermal_model.py` and updates the QEMU `TMP105` temperature sensor and `MAX31785` fan controller via QMP.
3. OpenBMC control: OpenBMC reads the virtual `hwmon` devices and drives `phosphor-fan-control` fan target RPMs without overwriting any D-Bus sensor properties.

QEMU patches in `patches/qemu/` (`0001-max31785-honor-rpm-mode.patch`, `0002-max31785-status-fans-byte.patch`, `0003-max31785-external-fan-feedback.patch`) keep BMC-commanded target RPM (`fanN-target`) separate from externally supplied actual tach feedback (`fanN-actual`).

## Thermal Model and Bridge

`src/thermal_model.py` (`ThermalModel`) models four chassis fans and a single lumped chassis temperature:

- Initial state: `ambient = 25.0` C, `temperature = 25.0` C, 4 fans at `10500.0` RPM.
- Fan inertia: first-order lag with a 2.0-second time constant (`1 - exp(-dt / 2.0)`).
- Airflow: `sum(rpm) / (4 * 10500.0)`.
- Cooling rate: `0.008 + 0.032 * airflow`.
- Heating rate: `0.30 + 1.20 * load` when `powered=True`, `0.0` when `powered=False`.
- Temperature integration: relaxes exponentially toward `ambient + heating / cooling` with rate `cooling * dt`.

`src/thermal_bridge.py` (`ThermalBridge`) shares the manager's BMC QMP socket:

- Discovers `child<max31785>` and `child<tmp105>` under `/machine/unattached` and sets `external-fan-feedback=true` on `MAX31785`.
- Steps when at least 1 second has elapsed since the previous update, clamping `dt` to at most 5 seconds.
- Reads `fan0-target` through `fan3-target`, writes rounded `fan0-actual` through `fan3-actual`, and writes `temperature` in millidegrees Celsius.
- Emits a `thermal_sample` JSON log line every 5 seconds containing `load_source`, `load`, `powered`, `temperature_c`, `target_rpm`, and `actual_rpm`.

## Load Input Contract

While `powered=True`, `ThermalBridge` reads `/lab/state/thermal-load.json`:

- `load`: numeric value in `[0, 1]`.
- `source`: either `manual` or `guest-proc-stat`.
- For `guest-proc-stat`, `received_at` must be within `[0, 5]` seconds of the host's `time.time()`. Missing, invalid, or stale samples fall back to `load = 1.0` with `load_source = "stale-guest-conservative"`.
- While `powered=False`, the bridge forces `load = 0.0` (`load_source = "host-off"`).

## x86 Fan Policy and Reset Behavior

Stock Witherspoon fan control gates its temperature-based speed changes on `OccActive=true`, which stays `false` on an x86 host. To enable temperature-driven fan regulation, build and stage the `pgood == 1`-gated x86 controller as described in [FAN-POLICY.md](FAN-POLICY.md) and [REAL-LOAD.md](REAL-LOAD.md).

Errors in `ThermalBridge.step` are logged as `thermal_error` without tearing down the manager loop. On a BMC QMP `RESET` event, `src/lab_manager.py` clears `ThermalBridge`'s cached device paths so `MAX31785` and `TMP105` are rediscovered and `external-fan-feedback` is re-enabled automatically. Because the staged x86 controller lives in `/tmp` and `/run`, re-run `scripts/run-thermal-cycle.py --mode stage` after a BMC restart.
