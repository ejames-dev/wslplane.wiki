# WSLPlane

**WSLPlane** is a lightweight Windows desktop utility for inspecting Windows host RAM alongside WSL2 `vmmemWSL` memory attribution, Hyper-V unreturned balloon lag, Linux VM memory X-Ray breakdowns, cgroup v2 + PSS process trees, and `/dev/dxg` / `/dev/nvidia*` GPU activity. It provides validated manual memory reclaim (`drop_caches`) and process controls (`SIGTERM`, `SIGKILL`, `renice`) while strictly observing a passive-watch invariant: **it never wakes a stopped WSL2 VM**.

**Current release: v0.1.0** (November 28, 2026) — see [Releases](https://github.com/ejames-dev/wslplane/releases) and [`CHANGELOG.md`](https://github.com/ejames-dev/wslplane/blob/main/CHANGELOG.md). An interactive browser preview (using a sample snapshot) is live at **[wslplane.evanjames010101.workers.dev](https://wslplane.evanjames010101.workers.dev)**.

---

## Highlights

- **Strict passive watch** — polls the Windows process table every 2 seconds via `sysinfo` for `vmmemWSL` / `vmmem`; when WSL2 is stopped, all collectors shut down and `wsl.exe` is never spawned.
- **Unreturned Hyper-V balloon attribution** — compares Windows `vmmemWSL` working set against Linux-held memory (`linux_held_kb`) to expose guest pages already freed inside Linux but not yet returned to Windows, highlighting lag above 256 MiB.
- **Linux VM Memory X-Ray** — 6-segment breakdown separating **App Anon**, **Shmem / tmpfs** (explicitly excluded from reclaimable cache), **Reclaimable Cache**, **Slab Reclaimable**, **Slab Unreclaimable**, and **Linux Free**, paired with vCPU count, Swap usage, and Linux PSI memory pressure (`some_avg10` / `full_avg10`).
- **Zero-dependency embedded Linux collector** — pure Python 3.10+ stdlib `/proc` NDJSON collector compiled into the Rust binary and atomically staged over stdin to `/tmp/wslplane-collector-v1.py` (`umask 077`, `chmod 700`). Works even with `automount=false` (zero `/mnt/c` 9P dependency), deduplicates VM metrics across multi-distro setups via `--no-vm`, and automatically falls back from `-u root` to the default user if needed.
- **Collapsible cgroup v2 + PSS workload tree** — multi-distro tabs, per-cgroup rollups, accurate `PSS` (with `Private_Dirty` and `SwapPss`, falling back to `RSS` when non-root), `/dev/dxg` and `/dev/nvidia*` GPU badges, substring filter, GPU-only filter, and sorting by memory, CPU %, or PID.
- **Validated manual controls** — `Drop Page Cache (1)`, `Drop All Caches (3)`, `SIGTERM`, two-click armed `SIGKILL`, and `renice` (`-20..=19` plus quick `+19`). Zero Tauri webview shell permissions; all validation and `wsl.exe` invocation happen in Rust.
- **Low-overhead system tray** — live tooltip with `vmmemWSL`, balloon lag, and host free RAM, quick cache-drop actions, and destroy-window-on-close so WebView2 memory is reclaimed while minimized to the tray.

## Download & install

Download the Windows x64 installer or portable archive from the [latest GitHub Release](https://github.com/ejames-dev/wslplane/releases/latest):

| Format | Asset | Notes |
| --- | --- | --- |
| NSIS installer | `WSLPlane_0.1.0_x64-setup.exe` | Standard per-user interactive Windows setup |
| MSI installer | `WSLPlane_0.1.0_x64_en-US.msi` | Windows Installer package |
| Portable archive | `WSLPlane_0.1.0_x64_portable.zip` | Standalone `wslplane.exe` plus docs; no installer required |
| Checksums | `SHA256SUMS.txt` | Verify with `Get-FileHash` (PowerShell) or `sha256sum -c` (WSL) |

Release binaries are currently unsigned, so Windows SmartScreen may warn on first launch; verify `SHA256SUMS.txt` before running. Requires Windows x64 with Microsoft Edge WebView2 and WSL2 distros with `python3` (3.10+ stdlib, no pip packages required).

Outside Tauri (or on macOS/Linux), you can inspect the UI in browser preview mode via `npm run dev` or the live preview at [wslplane.evanjames010101.workers.dev](https://wslplane.evanjames010101.workers.dev) using the **Load Sample Snapshot** toggle. See [Installation and developing](https://github.com/ejames-dev/wslplane/wiki/Installation-and-Developing) for full verification and prerequisite details.

## How it works

WSLPlane runs as a Tauri v2 desktop daemon on Windows that passively watches `vmmemWSL` and streams Schema v1 NDJSON snapshots from an embedded Python collector staged into each running WSL2 distro over stdin:

```text
┌────────────────────────── WSLPlane.exe (Windows / Tauri v2) ──────────────────────────┐
│                                                                                       │
│  React 19 UI (WebView2, destroyed on close) ◀── wslplane://* events ──┐               │
│        │ Tauri IPC (core:default only; no webview shell)              │               │
│        ▼                                                              │               │
│  commands.rs (validated kill/renice/drop_caches)              SharedState (RwLock)    │
│                                                                       ▲               │
│  System Tray (tray.rs: live tooltip, quick cache drop) ◀──────────────┤               │
│                                                                       │               │
│  watcher.rs (2s sysinfo poll for vmmemWSL / vmmem; never wakes stopped VM)            │
│        │ only while vmmemWSL is present                               │               │
│        ▼                                                              │               │
│  WslDistroProvider (providers/wsl_distro.rs, windowless wsl.exe)      │               │
└──────────────────────────┬────────────────────────────────────────────┴───────────────┘
                           │ stdin staging + stdout NDJSON (schema: 1, 1.5s interval)
                           ▼
┌──────────────────────────── WSL2 Utility VM (/proc) ──────────────────────────────────┐
│  Primary distro:   python3 -u /tmp/wslplane-collector-v1.py --interval 1.5            │
│  Secondary distro: python3 -u /tmp/wslplane-collector-v1.py --interval 1.5 --no-vm    │
│  Reads: /proc/meminfo, /proc/pressure/memory, /proc/<pid>/{stat,smaps_rollup,cgroup,fd}
└───────────────────────────────────────────────────────────────────────────────────────┘
```

All `wsl.exe` invocations set `WSL_UTF8=1` and `CREATE_NO_WINDOW` (`0x0800_0000`) on Windows so no console windows flash. See [Architecture and protocol](https://github.com/ejames-dev/wslplane/wiki/Architecture-and-Protocol) for the full passive-watch, multi-distro deduplication, and memory attribution details.

### Tech stack

| Layer | Technology |
| --- | --- |
| Desktop shell & backend | Tauri 2 (`2.12.7`), Rust 2021 (MSRV `1.77`), Tokio `1`, `sysinfo` `0.33`, `serde` / `serde_json`, `thiserror` `2` |
| Frontend UI | React 19 (`19.3.1`), TypeScript `5.8`, Vite `6`, `@tauri-apps/api` `2`, custom dark CSS |
| Linux collector | Embedded Python `3.10+` stdlib only (`agents/linux-agent/collector.py`, zero third-party deps) |
| Web preview hosting | Cloudflare Workers static assets (`cf`, `cloudflare.config.ts`, `public/_headers`) |
| Packaging & CI | GitHub Actions (`ubuntu-latest` + `windows-latest`), NSIS / MSI / portable `.zip` + `SHA256SUMS.txt` |

### Data model

All wire memory fields are expressed in **KiB** (`*_kb`) and mirror 1:1 between Rust (`src-tauri/src/models.rs`) and TypeScript (`src/types/telemetry.ts`):

- **Host & balloon state:** `HostMetrics` (`host_total_kb`, `host_available_kb`, `host_used_kb`, `wsl_running`, `vmmem_pid`, `vmmem_name`, `vmmem_working_set_kb`, `linux_held_kb`, `unreturned_balloon_kb`, `running_distros`).
- **VM Memory X-Ray:** `VmMetrics` (`cpu_cores`, `mem_total_kb`, `mem_available_kb`, `app_anon_kb`, `shmem_kb`, `reclaimable_cache_kb`, `slab_reclaimable_kb`, `slab_unreclaimable_kb`, `swap_total_kb`, `swap_used_kb`, optional `PsiMemory { some_avg10, full_avg10 }`).
- **Distro & workload tree:** `DistroSnapshot` (`schema: 1`, `ts_ms`, `distro`, `is_root`, optional `vm`, `cgroups: CgroupSummary[]`, `processes: Process[]`), where `Process` tracks `pid`, `ppid`, `name`, `cmdline`, `cgroup`, `mem_kb`, `mem_source` (`"pss"` | `"rss_fallback"`), `private_dirty_kb`, `swap_pss_kb`, `cpu_pct`, and `gpu_active`.
- **Hydration & controls:** `TelemetrySnapshot`, `KillSignal` (`"TERM"` | `"KILL"`), and `ActionResult { ok, message }`.

See [IPC and data model](https://github.com/ejames-dev/wslplane/wiki/IPC-and-Data-Model) for every field, invariant, and formula.

### API surface

**Tauri IPC commands** (`src-tauri/src/commands.rs`, all inputs validated in Rust):

| Command | Parameters | Behavior |
| --- | --- | --- |
| `get_telemetry_state` | *(none)* | Returns cached `TelemetrySnapshot` to hydrate the UI on launch or tray restore |
| `kill_process` | `distro`, `pid`, `signal` (`"TERM"` \| `"KILL"`) | Validates distro running + `pid > 1`; runs `wsl.exe -d <distro> -u root -- kill -<SIG> <pid>` |
| `renice_process` | `distro`, `pid`, `priority` (`-20..=19`) | Validates distro running + `pid > 1` + range; runs `wsl.exe -d <distro> -u root -- renice -n <priority> -p <pid>` |
| `drop_caches` | `distro`, `level` (`1` \| `3`) | Validates distro running + level; runs `sync` and writes `$1` to `/proc/sys/vm/drop_caches` |

**Tauri events** (Rust → Frontend): `wslplane://host-metrics`, `wslplane://distro-snapshot`, `wslplane://distro-stopped`, `wslplane://provider-error`.

**Linux collector CLI** (`agents/linux-agent/collector.py`): `--interval <sec>` (default `1.5`), `--top <N>` (default `0` = all), `--no-vm`, `--once`, `--pretty`.

## Developing

```bash
git clone https://github.com/ejames-dev/wslplane.git
cd wslplane

# Linux collector tests & standalone smoke check (Linux / WSL2, Python 3.10+)
python3 -m unittest discover -s agents/linux-agent -p "test_*.py" -v
python3 agents/linux-agent/collector.py --once --pretty

# Frontend browser preview & checks (Node 20+/22)
npm install
npm run typecheck
npm run build
npm run dev        # http://localhost:1420 (browser preview mode)
```

On Windows (Rust `1.77+` MSVC, Node.js, WebView2):

```bash
npm run tauri dev                  # Live desktop app
npm run tauri build                # Produce NSIS (.exe) and MSI (.msi) bundles

# Rust backend verification (from src-tauri/)
cargo fmt --all -- --check
cargo test --locked
cargo check --locked --all-targets
```

See [Installation and developing](https://github.com/ejames-dev/wslplane/wiki/Installation-and-Developing) for CI/release workflows and Cloudflare Workers preview deployment.

## Release history

| Version | Date | Theme |
| --- | --- | --- |
| `0.1.0` | 2026-11-28 | Initial release: passive Windows/`vmmemWSL` watcher, unreturned balloon attribution, Linux Memory X-Ray, stdin-staged `/proc` NDJSON collector, cgroup v2 + PSS + GPU workload tree, validated manual controls, low-overhead tray, and Windows NSIS/MSI/portable release builds |

Post-`v0.1.0` on `main`: added Cloudflare Workers static preview deployment (`cloudflare.config.ts`, `public/_headers`, `.github/workflows/deploy.yml`).

## Roadmap

Planned for `v0.2.0` / `v0.3.0` (explicitly deferred from `v0.1.0`):

- **`wslc` container provider** — plug container events, stats, logs, and lifecycle controls into the `WorkloadProvider` trait (`src-tauri/src/providers/mod.rs`) without changing `tray.rs`, `watcher.rs`, or the event bus.
- **Configuration editor** — side-by-side `.wslconfig` and `wslc/settings.yaml` editor.
- **Automated host-pressure governor** — policy-driven reclaim rules (whereas `v0.1.0` is strictly manual).
- **`.vhdx` bloat detection** — sparse/compact disk alerts.
- **Static Rust `musl` Linux agent** — compile `linux-agent` into a standalone binary to remove the in-distro `python3` requirement.

## Further reading

- **Wiki guides:**
  - [Architecture and protocol](https://github.com/ejames-dev/wslplane/wiki/Architecture-and-Protocol) — passive-watch invariants, multi-distro deduplication, staging transport, and memory formulas
  - [IPC and data model](https://github.com/ejames-dev/wslplane/wiki/IPC-and-Data-Model) — complete Tauri command/event reference, Rust/TS schemas, and collector CLI flags
  - [Installation and developing](https://github.com/ejames-dev/wslplane/wiki/Installation-and-Developing) — release verification, prerequisites, local dev, and CI/CD pipelines
- **Repository files:**
  - [`README.md`](https://github.com/ejames-dev/wslplane/blob/main/README.md) — project overview and quickstart
  - [`docs/protocol.md`](https://github.com/ejames-dev/wslplane/blob/main/docs/protocol.md) — Schema v1 NDJSON & Tauri IPC specification
  - [`CHANGELOG.md`](https://github.com/ejames-dev/wslplane/blob/main/CHANGELOG.md) — release changelog
  - [`agents/linux-agent/collector.py`](https://github.com/ejames-dev/wslplane/blob/main/agents/linux-agent/collector.py) — embedded zero-dependency `/proc` collector
  - [`src-tauri/src/providers/mod.rs`](https://github.com/ejames-dev/wslplane/blob/main/src-tauri/src/providers/mod.rs) — extensible `WorkloadProvider` trait
