# IPC and data model

This page documents every Tauri IPC command, event payload, Rust/TypeScript schema, and Linux collector CLI option in WSLPlane `v0.1.0`.

---

## Tauri IPC commands

Defined in [`src-tauri/src/commands.rs`](https://github.com/ejames-dev/wslplane/blob/main/src-tauri/src/commands.rs) and registered in [`src-tauri/src/lib.rs`](https://github.com/ejames-dev/wslplane/blob/main/src-tauri/src/lib.rs). All mutating commands validate inputs in Rust and verify that `host.wsl_running` is true and `distro` appears in `host.running_distros` so a stopped VM is never started.

| Command | Arguments | Returns | Validation & execution |
| --- | --- | --- | --- |
| `get_telemetry_state` | *(none)* | `Result<TelemetrySnapshot, CommandError>` | Reads a snapshot of `SharedState` (`host`, `distros`, `vm`, `last_error`). Invoked on mount to hydrate fresh or tray-recreated windows. |
| `kill_process` | `distro: string`, `pid: number`, `signal: "TERM" \| "KILL"` | `Result<ActionResult, CommandError>` | Valid distro (`[A-Za-z0-9._-]{1,128}`), distro running, `pid > 1`. Runs `wsl.exe -d <distro> -u root -- kill <-TERM\|-KILL> <pid>`. |
| `renice_process` | `distro: string`, `pid: number`, `priority: number` | `Result<ActionResult, CommandError>` | Valid running distro, `pid > 1`, `priority` in `-20..=19`. Runs `wsl.exe -d <distro> -u root -- renice -n <priority> -p <pid>`. |
| `drop_caches` | `distro: string`, `level: 1 \| 3` | `Result<ActionResult, CommandError>` | Valid running distro, `level` in `{1, 3}`. Runs `wsl.exe -d <distro> -u root -- sh -c "sync && printf '%s\n' \"$1\" > /proc/sys/vm/drop_caches" _ <level>`. |

### `CommandError` variants

Serialized as error strings across IPC:
- `InvalidDistro(String)` — distro name failed `[A-Za-z0-9._-]{1,128}` validation
- `DistroNotRunning(String)` — WSL is idle or the requested distro is not currently running
- `ProtectedPid(u32)` — rejected `pid <= 1`
- `InvalidPriority(i32)` — nice priority outside `-20..=19`
- `InvalidDropLevel(u8)` — drop level other than `1` or `3`
- `ExecutionFailed(String)` — underlying `wsl.exe` call failed or returned non-zero exit status

> **Note:** Manual control commands always invoke `wsl.exe -u root` (unlike collector telemetry, which supports non-root fallback). In the UI (`ActionBar.tsx`), `SIGKILL` additionally requires a two-click arm/confirm gesture that resets whenever the selected process changes.

---

## Tauri events (Rust → Frontend)

Defined in [`src-tauri/src/models.rs`](https://github.com/ejames-dev/wslplane/blob/main/src-tauri/src/models.rs) and [`src/types/telemetry.ts`](https://github.com/ejames-dev/wslplane/blob/main/src/types/telemetry.ts):

| Event name | Payload type | Emission cadence / trigger |
| --- | --- | --- |
| `wslplane://host-metrics` | `HostMetrics` | Every 2s host poll tick, and whenever a `DistroSnapshot` updates balloon attribution |
| `wslplane://distro-snapshot` | `DistroSnapshot` | Each Schema v1 NDJSON line parsed from a running distro collector (~1.5s) |
| `wslplane://distro-stopped` | `{ distro: string }` | When a previously tracked distro stops or its collector exits |
| `wslplane://provider-error` | `{ source: string, message: string }` | On non-fatal staging, I/O, NDJSON parse, schema mismatch, `wsl --list`, or tray cache-drop errors |

---

## Data model reference

All memory sizes are unsigned integers in **KiB** (`*_kb`).

### `HostMetrics`

| Field | Type (Rust / TS) | Description |
| --- | --- | --- |
| `ts_ms` | `u64` / `number` | Unix epoch timestamp in milliseconds |
| `host_total_kb` | `u64` / `number` | Windows physical RAM total |
| `host_available_kb` | `u64` / `number` | Windows available physical RAM |
| `host_used_kb` | `u64` / `number` | `host_total_kb - host_available_kb` (saturating) |
| `wsl_running` | `bool` / `boolean` | True only while `vmmemWSL`/`vmmem` is present in the Windows process table |
| `vmmem_pid` | `Option<u32>` / `number \| null` | PID of the matched `vmmem` process |
| `vmmem_name` | `Option<String>` / `string \| null` | Process name (e.g., `vmmemWSL`) |
| `vmmem_working_set_kb` | `u64` / `number` | Summed Windows working set across matching `vmmem` processes |
| `linux_held_kb` | `Option<u64>` / `number \| null` | Sum of active Linux VM categories from `VmMetrics::linux_held_kb()` |
| `unreturned_balloon_kb` | `u64` / `number` | `vmmem_working_set_kb.saturating_sub(linux_held_kb)` when running, else `0` |
| `running_distros` | `Vec<String>` / `string[]` | Running distro names returned by `wsl.exe --list --running --quiet` |

### `VmMetrics` & `PsiMemory`

| Field | Type (Rust / TS) | Source |
| --- | --- | --- |
| `cpu_cores` | `u32` / `number` | `os.cpu_count()` inside WSL2 VM |
| `mem_total_kb` | `u64` / `number` | `/proc/meminfo` `MemTotal` |
| `mem_available_kb` | `u64` / `number` | `/proc/meminfo` `MemAvailable` |
| `app_anon_kb` | `u64` / `number` | `/proc/meminfo` `AnonPages` |
| `shmem_kb` | `u64` / `number` | `/proc/meminfo` `Shmem` |
| `reclaimable_cache_kb` | `u64` / `number` | `max(0, Cached - Shmem) + Buffers` |
| `slab_reclaimable_kb` | `u64` / `number` | `/proc/meminfo` `SReclaimable` |
| `slab_unreclaimable_kb` | `u64` / `number` | `/proc/meminfo` `SUnreclaim` |
| `swap_total_kb` | `u64` / `number` | `/proc/meminfo` `SwapTotal` |
| `swap_used_kb` | `u64` / `number` | `max(0, SwapTotal - SwapFree)` |
| `psi_memory` | `Option<PsiMemory>` / `PsiMemory \| null` | `/proc/pressure/memory` (`some_avg10`, `full_avg10`); UI warns if `some_avg10 > 1` or `full_avg10 > 0.5` |

### `DistroSnapshot`, `CgroupSummary`, and `Process`

`DistroSnapshot` is both the Schema v1 NDJSON line emitted by `collector.py` and the Rust/TS snapshot object:

```json
{
  "schema": 1,
  "ts_ms": 1764369600000,
  "distro": "Ubuntu",
  "is_root": true,
  "vm": { "cpu_cores": 8, "mem_total_kb": 16777216, "...": "..." },
  "cgroups": [
    {
      "path": "/user.slice/user-1000.slice/session-1.scope",
      "proc_count": 3,
      "mem_kb": 4200000,
      "cpu_pct": 142.5,
      "gpu_active": true
    }
  ],
  "processes": [
    {
      "pid": 1482,
      "ppid": 1401,
      "name": "python3",
      "cmdline": "python3 train.py --epochs 10",
      "cgroup": "/user.slice/user-1000.slice/session-1.scope",
      "mem_kb": 3891200,
      "mem_source": "pss",
      "private_dirty_kb": 3840000,
      "swap_pss_kb": 0,
      "cpu_pct": 138.4,
      "gpu_active": true
    }
  ]
}
```

- `mem_source`: `"pss"` (from `/proc/<pid>/smaps_rollup`) or `"rss_fallback"` (from `/proc/<pid>/statm` when running non-root; `private_dirty_kb` and `swap_pss_kb` are `null`).
- `cpu_pct`: `%` of one logical CPU core; `null` on a process's first observed tick.
- `vm`: `null` on secondary distros started with `--no-vm`.

### `TelemetrySnapshot` & `ActionResult`

- `TelemetrySnapshot`: `{ host: HostMetrics, distros: Record<string, DistroSnapshot>, vm: VmMetrics | null, last_error: string | null }`
- `ActionResult`: `{ ok: boolean, message: string }`

---

## Linux collector CLI and environment variables

`agents/linux-agent/collector.py` can also be run standalone inside WSL2 or any Linux host:

| Flag / Env Var | Default | Description |
| --- | --- | --- |
| `--interval <float>` | `1.5` | Sample interval in seconds (minimum sleep floor `0.05s`) |
| `--top <int>` | `0` | Limit emitted `processes` to the top N by `mem_kb` (`0` = all; `cgroups` still aggregate every process) |
| `--no-vm` | `false` | Skip `/proc/meminfo` and `/proc/pressure/memory` (`"vm": null`) |
| `--once` | `false` | Emit one snapshot and exit `0` |
| `--pretty` | `false` | Indent JSON (`indent=2`) for terminal inspection |
| `WSL_DISTRO_NAME` | `"unknown"` | Distro label written into `DistroSnapshot.distro` (overridden by Rust with the targeted distro name if empty or `"unknown"`) |
| `WSL_UTF8=1` | Set by Rust | Forces UTF-8 output from `wsl.exe` |
| `TAURI_DEV_HOST` | *(unset)* | Optional host override in `vite.config.ts` for remote Vite/HMR dev (`port 1421`) |
