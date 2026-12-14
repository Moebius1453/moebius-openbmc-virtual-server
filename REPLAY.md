# Independent Integration Replay

This workflow brings up an isolated full-system integration instance using an explicit image tag and a dedicated state directory, without modifying an existing deployment.

## Prerequisites

The host requires Linux with Docker, Compose v2, KVM, and `qemu-img`.

Build the integration image first using `scripts/build-integration.sh` and the exported QEMU artifact directory:

```bash
bash scripts/build-integration.sh /path/to/qemu-artifacts my-openbmc-lab:replay
```

For thermal feedback experiments, build the thermal runtime images via `Dockerfile.thermal` and `Dockerfile.thermal-runtime` instead, and pass that image tag as `LAB_IMAGE`. Do not overwrite an image tag used by a running container.

Input data rules:

- Use a pristine firmware artifact or a powered-off adapted flash. Never copy a flash file while a QEMU process has it open.
- Use an immutable Debian cloud base image, not a live `host.qcow2`.
- Keep the cloud-init `seed.iso` outside Git.

## Prepare Independent State

Create a new state directory that does not already exist:

```bash
bash scripts/prepare-replay-state.sh "$FIRMWARE" "$DEBIAN_BASE" "$SEED_ISO" "$REPLAY_STATE"
```

The script copies the firmware flash, seed ISO, and Debian base image into `$REPLAY_STATE`, then creates a writable `debian/host.qcow2` overlay backed by `debian/base.qcow2`. Keep `debian/base.qcow2` unmodified while the overlay exists. If preparation fails, the partial directory is left in place for inspection without touching other directories.

## Adapt a Pristine BMC

If `$FIRMWARE` is an unadapted OpenBMC image, boot it once in an isolated BMC-only container using the patched integration image before launching full integration. Copy `scripts/`, `config/systemd/`, and `config/fan-monitor-single-tach.json` into `/tmp/replay-bundle` inside the BMC and run:

```sh
sh /tmp/replay-bundle/scripts/adapt_virtual_bmc.sh \
  /tmp/replay-bundle/config/fan-monitor-single-tach.json \
  /tmp/replay-bundle/scripts/bmc-soft-poweroff.sh \
  /tmp/replay-bundle
```

`adapt_virtual_bmc.sh` performs pre-write conflict checks (aborting on unknown differing files), stores backups and runtime scripts under `/var/lib/virtual-server-adaptation`, installs `/etc/phosphor-fan-presence/monitor/config.json`, masks hardware-specific power units, installs the soft-poweroff override, and enables `virtual-server-restore-power-output.service` and `virtual-server-power-loss.service` without restarting active services.

Stop the isolated BMC container before starting full integration against that flash. Never attach two QEMU instances to the same writable flash or guest disk.

## Start Full Integration

`compose.replay.yaml` binds loopback ports `2270` (BMC SSH -> 2222), `2470` (BMC HTTPS -> 2443), and `2271` (host SSH -> 2223) by default, configurable via `BMC_SSH_PORT`, `BMC_HTTPS_PORT`, and `HOST_SSH_PORT`. Ensure the chosen ports are free, then start the stack:

```bash
export KVM_GID=$(stat -c %g /dev/kvm)
export LAB_IMAGE LAB_STATE
sudo --preserve-env=KVM_GID,LAB_IMAGE,LAB_STATE docker compose -f compose.replay.yaml up -d
```

If you override any port variables, include them in `--preserve-env`. `compose.replay.yaml` does not require the Docker socket, `--privileged`, or a public QMP endpoint.

## Verification and Scope

After startup, verify:

1. BMC SSH reachability (`Ready` state, `/var/lib/virtual-server-adaptation` scripts intact, and lifecycle services active).
2. A power-on transition via D-Bus or Redfish brings the Debian guest to `systemctl is-system-running` (`running`).
3. A graceful shutdown request sends ACPI powerdown, exits the guest cleanly with `code=0`, drops `pgood` to `0`, and sets chassis power state to `Off`. An HTTP 200 response from Redfish only confirms request acceptance, not guest completion.

For staging the x86 fan controller and running CPU thermal cycles, continue with [REAL-LOAD.md](REAL-LOAD.md). SOL, host IPMI, fault injection, and snapshot/live migration are outside this replay scope.
