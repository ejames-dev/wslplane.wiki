# Installation and developing

---

## Installing WSLPlane on Windows

### Release artifacts (`v0.1.0`)

Download from [GitHub Releases](https://github.com/ejames-dev/wslplane/releases/tag/v0.1.0):

| Artifact | Format | SHA-256 |
| --- | --- | --- |
| `WSLPlane_0.1.0_x64-setup.exe` | NSIS installer (~1.31 MiB) | `37d2c50bd446879f5ee07afe552b60a6e7570f837d9dfd5b3dd89faba22d1729` |
| `WSLPlane_0.1.0_x64_en-US.msi` | MSI installer (~1.84 MiB) | `edc2257ac6d1840ee58214dab22a0acf01aa6114decc3fe8d6e276762c9a389c` |
| `WSLPlane_0.1.0_x64_portable.zip` | Portable bundle (~1.60 MiB; contains `wslplane.exe`, `README.md`, `LICENSE`, `CHANGELOG.md`, `docs/protocol.md`) | `1bf3d026456c59d0abcfd01b5581c8d87074f45190967fd556ad621340705e2` |
| `SHA256SUMS.txt` | Checksum manifest | `a851dbc47eb736f9f38052a306272a7fa0c56fceab3b6073aed44fcc9ad9ecf5` |

### Verifying downloads

Release binaries are currently unsigned (no Authenticode certificate configured in CI), so Windows SmartScreen may warn on first launch. Verify checksums first:

**PowerShell:**
```powershell
Get-FileHash .\WSLPlane_0.1.0_x64-setup.exe -Algorithm SHA256
```

**WSL / Linux:**
```bash
sha256sum -c SHA256SUMS.txt --ignore-missing
```

### Runtime prerequisites

- **Windows:** Windows x64 with Microsoft Edge WebView2 runtime and WSL2 (`wsl.exe` on `PATH`).
- **Inside running WSL2 distros:** `python3` (Python 3.10+ stdlib, zero pip dependencies) and standard POSIX tools (`sh`, `cat`, `chmod`, `mv`, `rm`, `sync`, `kill`, `renice`). Works even when `/etc/wsl.conf` sets `automount=false`.
- **Root vs. non-root behavior:** Telemetry collection attempts `wsl.exe -u root` first and gracefully falls back to the default user if unavailable (switching memory readings from `PSS` to `RSS` and limiting `/proc/<pid>/fd` GPU detection to the default user's processes). Manual controls (`drop_caches`, `kill_process`, `renice_process`) require root inside the target distro.

### Browser preview mode (no Windows / no Tauri)

Opening [wslplane.evanjames010101.workers.dev](https://wslplane.evanjames010101.workers.dev) or running `npm run dev` detects that `window.__TAURI_INTERNALS__` is absent and activates browser preview mode. Click **Load Sample Snapshot** in the header to explore a sample 32 GiB host / 16 GiB WSL2 VM snapshot with simulated manual control feedback (`[Preview] Would ...`).

---

## Local development

### 1. Linux collector agent

Runs on any Linux host or WSL2 distro with Python 3.10+:

```bash
# Run the 5 collector unit and live Schema v1 smoke tests
python3 -m unittest discover -s agents/linux-agent -p "test_*.py" -v

# Emit one formatted snapshot to inspect live /proc data
python3 agents/linux-agent/collector.py --once --pretty
```

### 2. Frontend (React 19 + TypeScript + Vite)

Requires Node.js 20+ (CI uses Node 22):

```bash
npm install
npm run typecheck    # tsc --noEmit
npm run build        # tsc --noEmit && vite build
npm run dev          # Vite dev server on http://localhost:1420 (strictPort)
npm run preview      # Preview built dist/ assets
```

### 3. Windows Tauri desktop app & Rust backend

Requires Windows x64, Rust `1.77+` (MSVC toolchain + `rustfmt`), Node.js, and WebView2:

```bash
# Launch desktop app with hot-reloading Vite frontend
npm run tauri dev

# Build release NSIS (.exe) and MSI (.msi) bundles
npm run tauri build

# Run Rust checks from src-tauri/
cd src-tauri
cargo fmt --all -- --check
cargo test --locked
cargo check --locked --all-targets
```

Release builds optimize for small footprint (`panic = "abort"`, `codegen-units = 1`, `lto = true`, `opt-level = "s"`, `strip = true`).

---

## CI/CD and preview deployment

| Workflow | Trigger | Jobs & checks |
| --- | --- | --- |
| [`.github/workflows/ci.yml`](https://github.com/ejames-dev/wslplane/blob/main/.github/workflows/ci.yml) | Push / PR to `main` | `collector` (Ubuntu, Python 3.12 unittests + `--once` smoke), `frontend` (Ubuntu, Node 22 `typecheck` + `build`), `tauri-windows` (Windows, `cargo fmt --check`, `cargo test --locked`, `cargo check --locked --all-targets`) |
| [`.github/workflows/release.yml`](https://github.com/ejames-dev/wslplane/blob/main/.github/workflows/release.yml) | Tag `v*.*.*` | Verifies tag matches `package.json`, `tauri.conf.json`, and `Cargo.toml`; runs collector + Rust + TS tests; builds NSIS, MSI, portable `.zip`, and `SHA256SUMS.txt`; creates a draft GitHub Release |
| [`.github/workflows/deploy.yml`](https://github.com/ejames-dev/wslplane/blob/main/.github/workflows/deploy.yml) | Push / PR to `main`, manual dispatch | Builds `dist/` and runs `npx cf deploy dist --dry-run` on PRs or `npx cf deploy dist` on `main` to publish the Cloudflare Workers preview (`cloudflare.config.ts`, `public/_headers`) |

Local preview deployment (when authenticated with Cloudflare):

```bash
npm run deploy   # npm run build && cf deploy dist
```
