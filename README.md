<p align="center">
  <img src="pc-view-logo.png" width="420" alt="PC View">
</p>

<h1 align="center">PC View</h1>

<p align="center">The computers of a LAN on one dashboard: CPU, memory, disks, power and temperatures, with their history</p>

A dashboard of the computers of a LAN with their history: CPU, memory and disk use, the power
drawn by the CPU, the CPU and drive temperatures, and the rest worth a glance (load, clock,
swap, network, drive throughput). One to eight computers on the screen with their charts, or
every computer in short. The same layout and
look as CAD View.

```
 computer 1 ──┐  pc-view-agent (C++): GET /metrics → JSON, once a second
 computer 2 ──┤                                                  ┌────────────────────┐
 ...          ├───── polled every 5 s ──────► pc-view server ─┤ history.db (SQLite)│
 computer N ──┘                               (Node.js, fastify) │ config.json, dashboard.json
                                                     │           └────────────────────┘
                                                     ▼ /api, server-sent events
                                              the dashboard (React) in any browser
```

## Installing

The packages are on the [latest release](https://github.com/ArkadiuszRaj/PC-View-release/releases/latest); the SHA-256 of every file is in its notes.

| what | file | how |
|------|------|-----|
| the server and the dashboard (Debian, Ubuntu) | `pc-view_<version>_amd64.deb` | `sudo apt install ./pc-view_<version>_amd64.deb`: the service `pc-view` on port 8080, the history in `/var/lib/pc-view`; then <http://localhost:8080/> and View › Hosts… |
| the server and the dashboard (macOS 12+, Apple silicon) | `pc-view-<version>-macos-arm64.zip` (the app), `…-macos-arm64.tar.gz` (the command line) | PC View.app dragged into Applications, its own window; the history kept while it is open, in `~/.local/share/pc-view`; the first time Privacy & Security › Open Anyway (README-macOS.txt in the .tar.gz) |
| the agent, on every computer measured | `pc-view-agent_<version>_<arch>.deb` (`amd64`, `arm64`, `armhf`: a Raspberry Pi) | `sudo apt install ./pc-view-agent_<version>_<arch>.deb`: the service `pc-view-agent` on port 9101; or installed from the dashboard over SSH |

The manual as PDF:
[PC-View-manual.pdf](https://github.com/ArkadiuszRaj/PC-View-release/releases/latest/download/PC-View-manual.pdf),
[PC-View-podrecznik.pdf](https://github.com/ArkadiuszRaj/PC-View-release/releases/latest/download/PC-View-podrecznik.pdf).

## Updates

A newer `.deb` installed the same way upgrades the server or the agent; the history and the settings stay.

## The page

The window follows the family's interface manifest (2.1, `docs/manifest-interfejsu.md` of
View-Shell); the manual, with its screenshots, is in the Help panel of the page (F1) and in
docs/manual.md (po polsku).

- **the menu bar**: the logo, **View** (Refresh, Back to the dashboard, **Tiles ▸** 1 2 4 6 8 or
  All in short, **Range ▸** 15m 1h 6h 24h 7d 30d, **Metrics on the tiles ▸**, **Hosts…**, the list
  of the computers, **Alerts…**, the thresholds and the notifications, Panels, Theme, Language,
  Full screen) and **Help** (Manual, Keyboard shortcuts, About), and how many are online
- **the toolbar**: Refresh (F5)
- **the rail** on the right: the **View** panel (the tiles, the range, the metrics) and the
  **Help** panel (the manual)
- **the alerts strip** under the toolbar, only while an alert is active: one button per
  alert (the computer, the metric, the value), a click opens the computer
- **a tile**: its computer, chosen in its header (the dashboard remembers it; on a new
  dashboard the tiles take the computers in order), the six numbers (CPU, RAM, disk, power,
  CPU and SSD temperature; a mark `!` / `!!` when one is high), and three charts for the
  range: use in %, the temperatures, the power. Hover: the values at the cursor; a resting
  mouse or a held finger: the long names. **↗** opens the computer in full
- **All**: a card per computer with the numbers and a CPU sparkline; a click opens it
- **a computer in full**: every metric on charts (use, temperatures, power, load, clock,
  network, drives), the drives (mount, device, used, throughput, temperature), the cores, the
  sensors
- **the status bar**: the choice of the computer, of the tiles and of the range, the time of the
  last poll; the size of the history and the version are in Help › About
- a computer that does not answer: a red dot, its tile and card outlined in red, and when it
  was last seen; its charts show the gap
- the layout, the chosen computers, the metrics and the range are kept by the server
  (`dashboard.json`), so every browser shows the same dashboard; the theme and the language
  are the browser's

The window's shared code (`src/view-shell/shell/`, with the update,
`src/view-shell/upgrade/`) is the git submodule `src/view-shell` (the View-Shell repository) and
is not changed here: fixes and additions go to View-Shell, then the submodule is moved
(`git -C src/view-shell pull && git add src/view-shell`; its own tests, `*.test.ts`, run with
`npm test`; after a clone `git submodule update --init src/view-shell`, make does it). The
interface manifest is there too, `src/view-shell/docs/manifest-interfejsu.md`.

## The agent, on every computer

`agent/`: C++23 (GCC 13+ or Clang 17+), Linux. It reads `/proc` and `/sys` once a second and
serves the last reading as JSON on `GET /metrics` (port 9101). No libraries beyond the C++
standard library and POSIX.

```sh
make agent                               # agent/build/pc-view-agent, static: the one file runs on any Linux
./agent/build/pc-view-agent --once       # one reading, as JSON, to check
sudo ./agent/build/pc-view-agent --sensors   # the sensors found and what is taken from them
./agent/build/pc-view-agent --port 9101  # serves; --bind 127.0.0.1 to limit it, --token SECRET to require one
sudo apt install ./artefacts/pc-view-agent_latest_amd64.deb   # the service, from `make deb-agent` (below)
sudo make install-agent                  # or by hand: /usr/local/bin and the unit, then systemctl enable --now pc-view-agent
```

### ARM boards (Raspberry Pi, Odroid)

Cross built on the PC, the same static binary and package, per architecture:

| board | OS | make | package |
|---|---|---|---|
| Odroid-N2+, C4, Raspberry Pi 3/4/5/Zero 2 W | 64-bit (arm64) | `make deb-agent-arm64` (`g++-aarch64-linux-gnu`, or `ARM64_TOOLCHAIN=<dir>`) | `pc-view-agent_latest_arm64.deb` |
| Raspberry Pi Zero / Zero W / 1 (ARMv6), any Pi | 32-bit (armhf) | `make deb-agent-armhf ARM_TOOLCHAIN=<dir>` (an ARMv6 hard-float glibc toolchain: `armv6-linux-<gcc>` of `build-cross-linux.sh` or a [Bootlin](https://toolchains.bootlin.com) armv6-eabihf one), or `g++-arm-linux-gnueabi` without it | `pc-view-agent_latest_armhf.deb` |

The 32-bit agent is built for ARMv6 (Bootlin) or ARMv5T (armel): the armhf toolchains of Debian and
Ubuntu make ARMv7 code, which stops with *Illegal instruction* on the ARMv6 of the Pi Zero;
the binary is static, so it runs on armhf Raspberry Pi OS all the same. `agent/cmake/armhf.cmake`
refuses a compiler whose default is ARMv7 or later. `make agents-arm`: both.

```sh
scp artefacts/pc-view-agent_latest_armhf.deb pi@raspberrypi:   # then on the board:
sudo apt install ./pc-view-agent_latest_armhf.deb
```

The CPU temperature comes from the thermal zones there (`cpu-thermal`, `soc_thermal`); there is
no CPU power reading on ARM (no RAPL).

### From the dashboard, over SSH

View › Hosts… → **Install…** in the row of a computer: the SSH user and its password (or none:
the server's own keys and ssh-agent), and the server does the rest with the system's `ssh`:
`uname -m` picks the binary (amd64, arm64, armhf), which is uploaded, tried once (`--once`: a
wrong architecture stops before anything is replaced), installed as
`/usr/local/bin/pc-view-agent` with `/etc/systemd/system/pc-view-agent.service` (the port of the
row's address) and `/etc/default/pc-view-agent` (the row's token), enabled, started and polled
until it answers. Not root: `sudo` with the same password. The password goes to `ssh` through
`SSH_ASKPASS` and to `sudo` on its stdin, for that one request: never on a command line, on disk
or in the hosts list. The host keys: trust on first use, in `<data>/known_hosts`.

The binaries: `--agents DIR` (`pc-view-agent-<arch>`), else the package's
`lib/pc-view/agents/` (`make packages` puts this architecture's agent there and the ARM ones
built before it: `make agent-arm64 agent-armhf packages`), else `agent/build*/` of the source
tree. Needs systemd on the computer and `openssh-client` on the server (Linux, macOS).

The token of a computer: `PC_VIEW_TOKEN=...` in `/etc/default/pc-view-agent` (a conffile of
the package), then `systemctl restart pc-view-agent`.

What it reads and where:

| what | where | notes |
|---|---|---|
| CPU %, per core | `/proc/stat` | the difference between two readings |
| clock, load | `cpufreq` in sysfs, `/proc/cpuinfo`, `/proc/loadavg` | |
| memory, swap | `/proc/meminfo` | used = total − available |
| file systems | `/proc/mounts` + `statvfs` | real file systems on `/dev/*`; the root first |
| drive throughput | `/proc/diskstats` | per drive, not per partition |
| network | `/proc/net/dev` | without `lo`, `veth*`, `docker*`, `br-*` |
| CPU temperature | hwmon `coretemp`, `k10temp`, `zenpower`, `cpu_thermal`; else `/sys/class/thermal` | the package / Tctl reading, else the hottest core |
| drive temperatures | hwmon `nvme`, `drivetemp`; else `smartctl` | `drivetemp` (SATA) is loaded by the service; `smartctl -A` once a minute for a drive hwmon has nothing for (smartmontools) |
| CPU power | `/sys/class/powercap/intel-rapl:*/energy_uj` (Intel and AMD Zen), else hwmon `amd_energy` / `power1_input` | **readable by root only** on most kernels: the systemd unit runs the agent as root |

A reading the kernel does not have (a VM without sensors, RAPL without root) is left out of
the JSON and shown as — on the page.

**No drive temperature?** `sudo pc-view-agent --sensors` lists every hwmon chip with its
readings, the thermal zones, the drives and what the agent took from them. The drive
temperature comes from the kernel's hwmon (`nvme` for NVMe drives; `drivetemp` for SATA
drives, a module the service loads with `modprobe drivetemp`, which binds only to drives
that answer SCT or SMART through libata). When `sensors` shows neither chip, the agent
asks `smartctl` instead (`apt install smartmontools`; a drive behind a USB bridge or a RAID
controller is reached that way too), once a minute, as root. A sleeping disk is left asleep
(`-n standby`) and has no reading until it wakes. With `--token` (or `PC_VIEW_TOKEN` in
`/etc/default/pc-view-agent`) every request needs `Authorization: Bearer <token>`; the
same token goes into the hosts list. The JSON (see `src/shared/types.ts`, `AgentReport`):

```json
{"agent":"pc-view-agent/0.4","host":"cad","os":"linux","t":1793982534.72,"uptime_s":619.7,
 "cpu":{"pct":12.5,"cores":8,"freq_mhz":3400,"load1":0.5,"load5":0.3,"load15":0.2,"temp_c":54,"power_w":23.4,"per_core":[10,15,...]},
 "mem":{"total":16867418112,"used":4952514560,"pct":29.4,"swap_total":0,"swap_used":0},
 "disks":[{"mount":"/","dev":"nvme0n1","total":2.7e11,"used":9.0e10,"pct":22,"read_bps":57174,"write_bps":0,"temp_c":41}],
 "temp":{"cpu_c":54,"ssd_c":41,"sensors":[{"chip":"coretemp","label":"Package id 0","c":54}]},
 "net":{"rx_bps":608,"tx_bps":2035}}
```

Windows: not yet. The server does not care what answers `GET /metrics`, so a Windows agent
is a second `metrics_win.cpp` (PDH for CPU and disk, `GlobalMemoryStatusEx`; the temperatures
and the power need LibreHardwareMonitor or a driver, which is the part worth deciding on).
Until then a Windows box can be shown with
[Windows Exporter](https://github.com/prometheus-community/windows_exporter) and a small
adapter, or left out.

## The server

Node.js 22.13 or later (SQLite is built into it: no native module to build). Without the
package:

```sh
npm ci
npm run build                      # dist/: the page and the server
node bin/pc-view.js --demo         # eight computers that do not exist, with 30 days of history
node bin/pc-view.js --host 0.0.0.0 --port 8080    # for real: the LAN, the hosts list from View › Hosts…
npm run dev                        # development: vite on :4500 with the demo server on :4510
npm run typecheck && npm test      # the types and the tests (vitest)
```

Options: `--port N` (8080), `--host H` (127.0.0.1), `--data DIR` (`~/.local/share/pc-view`),
`--poll S` (5), `--demo`. The data folder holds `config.json` (the hosts), `dashboard.json`
and `history.db`. `packaging/pc-view.service` runs it as a service (the package installs it).

`config.json`, also edited from the page (View › Hosts…, with a **Test** of each address):

```json
{ "hosts": [
  { "id": "cad", "name": "CAD", "url": "http://192.168.1.10:9101", "token": "secret" },
  { "id": "render", "name": "Render", "url": "http://192.168.1.11:9101" }
] }
```

The `id` names the computer in the history: once set, keep it (renaming the name is free).

### The history

Every poll goes to `samples` (kept 2 days); once a minute the finished minutes are summed up
into `rollup` (the mean and the maximum of each metric per minute, kept 120 days). A chart
asks for buckets of `step` seconds (about 400 per range, no finer than the poll): from the
samples while they are there, else from the rollup. Eight computers polled every 5 s take
about 25 MB a day of samples and 2 MB a day of rollup.

### The alerts

A metric at or above a threshold for long enough raises an alert; below the warning
threshold for long enough clears it; a computer that does not answer for long enough is
offline. Every change is sent to the notifiers, kept in the history (`alerts` in
`history.db`, seen under View › Alerts…) and shown in a strip under the toolbar (a click opens
the computer). The stat tiles use the same thresholds for their `!` / `!!` marks.

The thresholds to start from (View › Alerts…, or `alerts` in `config.json`); high is bad
everywhere, so one number per level:

| metric | warning | critical | for |
|---|---|---|---|
| CPU % | 85 | 95 | 600 s (a render may run flat out for a while) |
| RAM % | 85 | 95 | the general 60 s |
| swap % | 50 | 80 | |
| disk % (the root file system) | 85 | 95 | |
| CPU temperature °C | 80 | 90 | |
| SSD temperature °C | 60 | 70 | |
| power W | — | — | off until a value is set |
| offline | | critical after 60 s without an answer | |

The timing, general: **for** 60 s (a value must stay at or above the threshold this long,
unless the metric has its own `forS`; a spike shorter than that is not an alert),
**clear** 120 s (below the warning threshold this long before the alert is cleared; up again
in between starts the clock over), **offline** 60 s, **repeat** 0 (an alert still active
is sent again this often; 0: raised, escalated and cleared only). A warning that rises to
the critical threshold is sent again as *escalated*; a critical one that falls to warning
stays until cleared. A computer taken off the hosts list has its alerts cleared.

Per computer: `"hosts": { "render": { "cpu": { "warning": 98, "critical": 100, "forS": 3600 } } }`
in the `alerts` of `config.json` replaces the general rule of that metric for that
computer (the dialog edits the general ones).

The notifications, each with a **from** level (warning or critical) and whether the
clearing is sent too:

| type | where | notes |
|---|---|---|
| `webhook` | a URL | `POST` with JSON: `{event, level, host, hostName, metric, value, threshold, since, until, title, text}`; `token` as `Authorization: Bearer` |
| `ntfy` | the topic URL, e.g. `https://ntfy.sh/pc-view-x7k2` | push to a phone with the [ntfy](https://ntfy.sh) app (or a self-hosted ntfy); priority *urgent* for critical, *high* for warning; `token` for a protected topic |
| `telegram` | the chat id | `token`: the bot token from BotFather; the bot must have been written to once |
| `command` | a shell command | **set by hand in `config.json` only** (the page cannot add one: the server has no login, so a command from the browser would be a way in). Runs with `ALERT_EVENT`, `ALERT_LEVEL`, `ALERT_HOST`, `ALERT_HOST_NAME`, `ALERT_METRIC`, `ALERT_VALUE`, `ALERT_THRESHOLD`, `ALERT_TITLE`, `ALERT_TEXT` in the environment and the JSON on stdin. E-mail: `mail -s "$ALERT_TITLE" admin@example.com` |

Besides these, the page itself notifies through the browser (View › Alerts… → *Notify in this
browser*) while it is open. **Send a test** sends a test notification to every notifier of
the dialog and shows what each answered. The language of the notifications is set there
too. A notification:

```
🔴 Critical: Render – CPU temp 92 °C
Render – CPU temp
92 °C, threshold 90 °C
since 06.11 16:40
```
```
✅ OK: Render – CPU temp
Render – CPU temp
71 °C, was critical for 14 min
```

`config.json` with the alerts:

```json
{ "hosts": [ { "id": "render", "name": "Render", "url": "http://192.168.1.11:9101" } ],
  "alerts": {
    "rules": { "cpu": { "warning": 85, "critical": 95, "forS": 600 }, "temp_cpu": { "warning": 80, "critical": 90 } },
    "hosts": { "render": { "temp_cpu": { "warning": 88, "critical": 95 } } },
    "forS": 60, "clearS": 120, "offlineS": 60, "repeatS": 0, "lang": "pl",
    "notifiers": [
      { "type": "ntfy", "target": "https://ntfy.sh/pc-view-x7k2", "minLevel": "warning", "onClear": true },
      { "type": "command", "target": "mail -s \"$ALERT_TITLE\" admin@example.com", "minLevel": "critical", "onClear": true }
    ] } }
```

### The API

| | |
|---|---|
| `GET /api/state` | the hosts with their last reading, the dashboard, the poll, the version |
| `GET /api/events` | server-sent events: `state` once, then `round` (the hosts and the active alerts) after every poll, and `alerts` (the events) as they happen |
| `GET /api/history?host=cad&metrics=cpu,ram&from=&to=&step=` | the buckets: `t[]`, `avg{}`, `max{}` |
| `GET` / `PUT /api/dashboard` | the dashboard (layout, slots, metrics, range) |
| `GET` / `PUT /api/hosts`, `POST /api/hosts/test` | the hosts list; a try of one agent |
| `POST /api/hosts/install` | the agent installed on a computer over SSH (`{host, user, password?, sshPort?}`) |
| `GET /api/alerts` | the active alerts and the last 100 |
| `GET` / `PUT /api/alerts/rules`, `POST /api/alerts/test` | the thresholds and the notifiers; a test notification to the notifiers given |
| `GET /api/stats` | the rows and the size of the history |

Anyone who reaches the server can look at the dashboard; a change (every `PUT` and `POST`:
the hosts, the alerts, the dashboard, a test, an installation) needs the **admin key**, made
once in the data folder (`admin.key`, readable by its owner only) and printed at every start
(`journalctl -u pc-view`). The page asks for it before the first change and keeps it. The
secrets are never shown: an agent's token and a notifier's token come back as `(kept)`, and
`(kept)` sent back keeps them. Run it on the LAN only all the same (`--host 0.0.0.0` behind
the router): the page speaks plain HTTP, so the key, and the SSH password of an agent's
installation, cross the LAN unencrypted; for more, 127.0.0.1 behind a reverse proxy with TLS.

## Why not Prometheus + Grafana

It would do: `node_exporter` reads the same `/proc`, `/sys` and RAPL, Prometheus keeps the
history, Grafana draws it. It is three services to run and a dashboard that is Grafana's,
not this one's. PC-View is one binary per computer and one small server, with the page
made for exactly this: a tile per computer, the six numbers, the three charts. Should the
fleet grow past what SQLite is comfortable with (hundreds of computers), the collector can
write to Prometheus instead and the page stay the same.

## Licence

Copyright © 2024–2026 Arkadiusz Raj. Freeware: free to use, also commercially, and to pass on
unmodified; no warranty. The full text: [LICENSE](LICENSE); the components of other authors in
a package and their licences (Node.js, fastify, React, uPlot; in the agent the C and C++
libraries it is linked with): its THIRD-PARTY-NOTICES.

