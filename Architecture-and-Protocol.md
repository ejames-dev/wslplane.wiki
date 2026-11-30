# Architecture and protocol

WSLPlane combines a Rust/Tauri v2 Windows host daemon, a React 19 UI, and an embedded Python 3 `/proc` collector to attribute Windows `vmmemWSL` RAM down to Linux cgroups and processes without waking stopped WSL2 instances or relying on `/mnt/c` file sharing.

---

## Core safety and passive-watch invariants

1. **Never wakes a stopped WSL2 VM**
   - `src-tauri/src/watcher.rs` polls the Windows process table every **2 seconds** via `sysinfo` (`ProcessRefreshKind::nothing().with_memory()`), checking strictly for `vmmemwsl`, `vmmemwsl.exe`, `vmmem`, or `vmmem.exe` (case-insensitive).
   - When no matching process exists, WSLPlane calls `provider.stop_all()`, clears distro and VM state, updates the tray tooltip to idle, and **never invokes `wsl.exe`**.
   - Every mutating command (`kill_process`, `renice_process`, `drop_caches`) and tray cache-drop action verifies `host.wsl_running` and `host.running_distros` before touching `wsl.exe`.
2. **Zero webview shell permissions**
   - `src-tauri/capabilities/default.json` grants only `"core:default"` to window `["main"]`.
   - No Tauri shell plugin or arbitrary command execution exists; all `wsl.exe` calls are compiled in Rust (`providers/wsl_distro.rs`, `watcher.rs`, `commands.rs`).
3. **Strict Rust-side validation and injection resistance**
   - Distro names must match `[A-Za-z0-9._-]+` (1–128 chars).
   - PIDs `<= 1` are rejected in both Rust and the UI.
   - `renice` priority is bounded to `-20..=19`; `drop_caches` level is restricted to `1` or `3`.
   - `kill` and `renice` are invoked directly without a shell; `drop_caches` passes the validated level as positional argument `$1` to `sh -c`.
4. **Windowless `wsl.exe` execution**
   - `providers::wsl_command()` sets `WSL_UTF8=1` and, on Windows, `CREATE_NO_WINDOW` (`0x0800_0000`) on every `wsl.exe` subprocess so no terminal windows flash.
5. **No `/mnt/c` 9P dependency (`automount=false` safe)**
   - `collector.py` is embedded at compile time (`include_str!("../../agents/linux-agent/collector.py")`) and staged into the Linux distro over stdin.
6. **Zero-overhead tray idle footprint**
   - Closing the main window destroys the `WebviewWindow` to release WebView2 memory while `RunEvent::ExitRequested` calls `api.prevent_exit()` unless `Quit WSLPlane` was clicked in the tray menu.

---

## Component topology

### 1. Passive host watcher (`src-tauri/src/watcher.rs`)

Runs two coordinated Tokio tasks:

- **Host poll loop (2s, `MissedTickBehavior::Skip`):** Refreshes physical RAM (`total_memory`, `available_memory`) and sums working-set memory across any running `vmmemWSL`/`vmmem` processes.
  - When running: calls `wsl.exe --list --running --quiet`, decodes either UTF-8 (with optional BOM) or UTF-16LE (with or without BOM) via `decode_wsl_list_output`, reconciles collectors via `WslDistroProvider::sync_targets`, recomputes unreturned balloon lag, emits `wslplane://host-metrics`, and refreshes the tray tooltip.
  - When stopped: stops all collectors, clears `distros` and `vm`, emits idle `HostMetrics`, and sets the idle tray tooltip.
- **Provider event consumer:** Reads `ProviderEvent` messages (`DistroSnapshot`, `DistroStopped`, `Error`) from an unbounded `mpsc` channel, updates `SharedState`, recomputes `unreturned_balloon_kb` whenever `snapshot.vm` updates, forwards Tauri events to any open window, and updates the tray tooltip.

### 2. Extensible provider layer (`src-tauri/src/providers/`)

`providers/mod.rs` defines the `WorkloadProvider` trait (`id`, `sync_targets`, `stop_all`) so future providers such as `wslc` can plug in beside `WslDistroProvider` without altering `watcher.rs`, `tray.rs`, or the event bus.

`WslDistroProvider` (`providers/wsl_distro.rs`) manages per-distro collector tasks:

- **Multi-distro VM deduplication:** Because WSL2 distros share one utility VM kernel, only one active collector gathers `/proc/meminfo` and `/proc/pressure/memory`. Additional distros launch with `--no-vm`. If the primary VM-collecting distro exits, `WslDistroProvider` automatically recycles the first remaining distro so VM telemetry resumes seamlessly.
- **Root-first staging with automatic fallback:** Staging attempts `wsl.exe -d <distro> -u root` first (required for `/proc/<pid>/smaps_rollup` PSS and cross-user `/proc/<pid>/fd` GPU detection) and falls back to the distro's default user if root invocation fails.
- **Atomic stdin staging:** The embedded Python collector is written without touching `/mnt/c`:

```sh
umask 077 && rm -f /tmp/wslplane-collector-v1.py.tmp && cat > /tmp/wslplane-collector-v1.py.tmp && chmod 700 /tmp/wslplane-collector-v1.py.tmp && mv -f /tmp/wslplane-collector-v1.py.tmp /tmp/wslplane-collector-v1.py
```

- **Collector spawn and cleanup:** Launches `wsl.exe -d <distro> [-u root] -- python3 -u /tmp/wslplane-collector-v1.py --interval 1.5 [--no-vm]` with `kill_on_drop(true)`. Stopping a collector sends a `oneshot` stop signal and aborts the task cleanly.

### 3. Linux collector (`agents/linux-agent/collector.py`)

Pure Python 3.10+ stdlib `/proc` sampler emitting one compact NDJSON line per tick (`schema: 1`):

- **VM telemetry (unless `--no-vm`):** Parses `/proc/meminfo` and `/proc/pressure/memory`.
- **Process scan:** Iterates numeric `/proc/<pid>` entries:
  - `/proc/<pid>/stat` — handles spaces and parentheses inside `comm` using `find("(")` and `rfind(")")`.
  - `/proc/<pid>/smaps_rollup` — reads `Pss`, `Private_Dirty`, and `SwapPss` (skips kernel threads without `Pss:`; falls back to `/proc/<pid>/statm` resident pages on `PermissionError` with `mem_source: "rss_fallback"`).
  - `/proc/<pid>/cgroup` — prefers cgroup v2 unified hierarchy (`0::`), falls back to the first non-`/` v1 path, and defaults to `"/"`.
  - `/proc/<pid>/fd` — checks symlink targets starting with `/dev/dxg` or `/dev/nvidia` to flag `gpu_active`.
  - `/proc/<pid>/cmdline` — NUL-joined and capped at 256 characters, falling back to `comm`.
- **CPU accounting:** Keys tick deltas by `(pid, starttime)` to avoid PID-reuse spikes: `cpu_pct = round((delta_ticks / CLK_TCK / dt_sec) * 100.0, 2)` (`null` on first observed tick).
- **Cgroup rollups:** Aggregates `proc_count`, `mem_kb`, `cpu_pct`, and `gpu_active` across all scanned processes before applying any `--top N` truncation, sorting both cgroups and processes by `mem_kb` descending.
- **Clean shutdown:** Resets `SIGPIPE` to `SIG_DFL` and exits `0` quietly on `BrokenPipeError` or `KeyboardInterrupt`.

### 4. System tray (`src-tauri/src/tray.rs`)

- **Tooltip formats:**
  - Idle: `WSLPlane — WSL idle (0.00 GB) | Host Free: <X.XX GB>`
  - Active (no balloon lag): `WSLPlane — <vmmem_name>: <X.XX GB> | Host Free: <X.XX GB>`
  - Active (with balloon lag): `WSLPlane — <vmmem_name>: <X.XX GB> | Balloon: <X.XX GB> | Host Free: <X.XX GB>`
- **Actions:** Left-click restores or recreates the main `WebviewWindow` from `tauri.conf.json` (which immediately hydrates via `get_telemetry_state`); right-click exposes `Open WSLPlane`, `Drop Page Cache (1)`, `Drop All Caches (3)` (targeting the first running distro), and `Quit WSLPlane`.

---

## Memory accounting formulas

### Linux VM Memory X-Ray (6 segments)

Computed inside `collector.py` from `/proc/meminfo` (all values in KiB):

| Segment | Formula | Reclaimable via `drop_caches`? |
| --- | --- | --- |
| **App Anon** | `AnonPages` | No (process heap / anonymous pages) |
| **Shmem / tmpfs** | `Shmem` | No (IPC & tmpfs; explicitly excluded from cache) |
| **Reclaimable Cache** | `max(0, Cached - Shmem) + Buffers` | Yes (`level = 1` or `3`) |
| **Slab Reclaimable** | `SReclaimable` | Yes (`level = 3`) |
| **Slab Unreclaimable** | `SUnreclaim` | No (pinned kernel objects) |
| **Linux Free** | `max(0, mem_total_kb - linux_held_kb)` | Already free inside guest |

### Host RAM & Unreturned Hyper-V Balloon

Computed in Rust (`src-tauri/src/models.rs`):

```text
linux_held_kb         = app_anon_kb + shmem_kb + reclaimable_cache_kb
                        + slab_reclaimable_kb + slab_unreclaimable_kb
unreturned_balloon_kb = vmmem_working_set_kb.saturating_sub(linux_held_kb)
```

- When `unreturned_balloon_kb` exceeds **256 MiB** (`262,144 KiB`), the UI highlights the Unreturned Balloon KPI tile in amber.
- The 4-segment host bar splits Windows RAM into **Windows Apps** (`max(0, host_used_kb - vmmem)`), **Linux Held** (`max(0, vmmem - unreturned_balloon_kb)`), **Unreturned Balloon**, and **Windows Free** (`host_available_kb`).

---

## Related pages

- [IPC and data model](https://github.com/ejames-dev/wslplane/wiki/IPC-and-Data-Model)
- [Installation and developing](https://github.com/ejames-dev/wslplane/wiki/Installation-and-Developing)
- [`docs/protocol.md`](https://github.com/ejames-dev/wslplane/blob/main/docs/protocol.md)
