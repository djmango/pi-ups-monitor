# pi-ups-monitor

Headless Raspberry Pi image that watches a UPS and reports to [Healthchecks.io](https://healthchecks.io).

When wall power drops, Healthchecks gets an immediate `/fail` ping so you can fix wiring or untrip a breaker before the battery runs out. While everything is fine it heartbeats with UPS stats (charge, load, runtime).

Same provisioning pattern as the [Great Man Theory](https://github.com/djmango/great-man-theory) kiosk boards: SOPS-encrypted secrets, Wi-Fi + SSH key baked at build time, Tailscale enrollment on first boot.

## What you get

- Debian Bookworm image via `rpi-image-gen` (Docker on macOS)
- SSH key-only access, unique hostname per board
- Wi-Fi via NetworkManager + Tailscale
- `ups-monitor` timer that polls the UPS and pings Healthchecks
- Backends: **NUT** (`upsc`) or a generic **HTTP JSON** UPS API
- chrony for clock discipline (see [Clock](#clock))

## Healthchecks setup

Create two checks:

| Check | Purpose | How this repo uses it |
| --- | --- | --- |
| **Heartbeat** | Pi is alive | Success ping every poll with JSON log |
| **Mains** | Wall power present | Success on AC, `/fail` when on battery |

Point `HEALTHCHECKS_HEARTBEAT_URL` and `HEALTHCHECKS_MAINS_URL` at the ping URLs (full `https://hc-ping.com/<uuid>`).

Suggested periods: heartbeat period ≈ poll interval (60s), grace a few minutes. Mains period can be longer; the important part is the `/fail` on power loss.

## Clock

The board has no real-time clock, so it boots with a stale time. A stale clock breaks the report without raising an error: curl rejects the Healthchecks TLS certificate as "not yet valid", so every ping is lost while the service still exits 0. Healthchecks then sees a missing heartbeat and marks the check down after the grace period, which looks exactly like the Pi being switched off.

The image installs **chrony**, enables it, and writes `/etc/chrony/conf.d/10-ups-board.conf`, which steps the clock instead of slewing it. `systemd-timesyncd` was tried first and never polled on this hardware, so it is not part of the image. chrony and `systemd-timesyncd` both provide `time-daemon`, so only one can be installed.

Check the clock on a board with:

```bash
timedatectl
chronyc tracking
```

## Secrets vs config

Non-secret settings live in plain `config.yaml` (backend, poll interval, device class, etc.).

Credentials and ping URLs live in SOPS-encrypted `secrets.yaml`:

```bash
bun run init-sops   # or: ./scripts/build-image.sh --init-sops
sops secrets.yaml
```

`secrets.yaml` and `.sops.yaml` are gitignored. Recipients are your **SSH ed25519 public key** (same pattern as GMT). SOPS labels that under the `age:` field — that is not a separate `age-keygen` key; it is still your SSH key. Decrypt uses `~/.ssh/id_ed25519` (override with `SOPS_AGE_SSH_PRIVATE_KEY_FILE`).

## Build & flash

```bash
bun run build
bun run flash -- --disk diskN --yes
```

Requires [Raspberry Pi Imager](https://www.raspberrypi.com/software/) on macOS for verified flashes.

Device class defaults to `pi3` (Pi 3B / 3B+ rev 1.2). Override with `RPI_DEVICE_CLASS`: `pi3`, `pi4`, `pi5`, `cm4`, `cm5`, or `zero2w`.

## On the Pi

```bash
sudo ups-board-status
systemctl status ups-monitor.timer ups-monitor.service
journalctl -u ups-monitor.service -n 50
```

Logs also land on the boot partition (`/boot/firmware/ups-*.log`) so you can read them from macOS without booting the board.

## UPS backends

### NUT / APC USB (default)

Image includes `nut-server` + `usbhid-ups` preconfigured for a local APC USB UPS (e.g. Back-UPS ES). Set:

```yaml
UPS_BACKEND: nut
UPS_NUT_NAME: ups@localhost
```

### HTTP JSON API

If your UPS exposes an HTTP status endpoint:

```yaml
UPS_BACKEND: http
UPS_HTTP_URL: https://ups.local/api/status
UPS_HTTP_ON_BATTERY_PATH: status.onbattery   # dotted path; truthy = on battery
UPS_HTTP_BATTERY_PERCENT_PATH: battery.charge
UPS_HTTP_RUNTIME_SECONDS_PATH: battery.runtime
UPS_HTTP_LOAD_PERCENT_PATH: ups.load
```

Boolean-ish values accepted for on-battery: `true`/`false`, `1`/`0`, `yes`/`no`, `OB` (NUT-style).

## Other UPS hosts

Not every UPS is on a Pi. The rack UPS (CyberPower CP1500PFCLCDa, USB on the
pve2 Proxmox host) uses the same two Healthchecks checks and the same payload
shape, but the monitor is a systemd timer instead of a Pi image.

There, NUT runs on the Proxmox host that owns the USB device and the monitor
is a systemd timer on a separate host reading `upsc cyberpower@pve2` over the
LAN. It reuses these two checks and this JSON payload shape, in a private
infrastructure repo rather than an image build.

## Recovery

```bash
./scripts/read-sd-logs.sh diskN
./scripts/inspect-sd.sh diskN
```

SSH over Tailscale after enrollment, then `sudo ups-board-status`.

## License

Original project work in this revision is source-available under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE). This covers original configuration and build scripts, not the OS image, firmware, packages or other upstream inputs.

[Earlier versions](https://github.com/djmango/pi-ups-monitor/tree/3fadccbd37b63360c57baae013460af31cb41b25) retain their original terms. Third-party rights and notices are unchanged.

New original contributions must be offered under MITNC-1.0 unless agreed otherwise in writing. Identify third-party material and its license when submitting.
