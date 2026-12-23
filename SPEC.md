# Specification: Ping Monitor

## Assumptions
1. **Tech stack:** **Tauri v2** (Rust backend + vanilla HTML/CSS/JS frontend, no JS bundler/framework) — compiles to a single ~5 MB standalone binary with zero runtime dependencies (uses built-in Windows Edge WebView2 / Linux WebKitGTK) and ~25 MB RAM.
2. **ICMP ping without admin rights:** Uses OS `ping` subprocesses (`ping -n 1 -w 2500` on Windows with `CREATE_NO_WINDOW`; `ping -c 1 -W 3` on Linux) via `tokio` async tasks every 2.0 seconds so no elevated privileges or raw-socket capabilities are needed.
3. **Config storage:** Stores the device alias/IP/group list as JSON in the OS app config directory (`%APPDATA%\PingMonitor\devices.json` on Windows; `~/.config/ping-monitor/devices.json` on Linux) using atomic write-then-rename.
4. **History window:** Keeps the last 30 samples per device (~60 seconds at 2s intervals) in memory only; no disk history logging.

---

## 1. Objective
- **Who:** Developer monitoring 4–6 local/LAN devices (robots, VMs, servers) on Windows (primary) and Linux (secondary).
- **Why:** Provide one lightweight, always-running taskbar flyout to check device reachability/latency trends at a glance and copy device IPs from a personal alias-to-IP directory.
- **UX reference:** Approved layout, tokens, states, and accessibility rules in [docs/ux-design.md](docs/ux-design.md) and [docs/ux-prototype.html](docs/ux-prototype.html).

## 2. Commands
```powershell
# Prerequisite (one-time): install Rust toolchain via rustup
# https://rustup.rs  (and Tauri CLI: cargo install tauri-cli --version "^2")

# Run in development mode
cargo tauri dev

# Build standalone release binary (~5 MB, zero runtime deps)
cargo tauri build

# Run Rust unit tests
cargo test --manifest-path src-tauri/Cargo.toml

# Lint and format check
cargo fmt --manifest-path src-tauri/Cargo.toml --check
cargo clippy --manifest-path src-tauri/Cargo.toml -- -D warnings
```

## 3. Project Structure
```text
Ping-Monitor/
├── SPEC.md
├── README.md
├── .gitignore
├── .gitattributes
├── docs/
│   ├── intent/ping-monitor.md
│   ├── ux-design.md
│   └── ux-prototype.html
├── ui/                         # Static vanilla HTML/CSS/JS frontend (no bundler)
│   ├── index.html
│   ├── styles.css
│   └── app.js
└── src-tauri/
    ├── Cargo.toml
    ├── tauri.conf.json         # Frameless 380px flyout, tray config, no taskbar entry
    ├── capabilities/default.json
    ├── icons/                  # Static monochrome/neutral tray icon
    └── src/
        ├── main.rs             # Windows subsystem entry point
        ├── lib.rs              # Tauri app builder, commands, tray & window positioning
        ├── models.rs           # Device, PingSample, StatusLevel, 30-sample ring buffer
        ├── pinger.rs           # Cross-platform async ICMP ping & RTT output parser
        └── storage.rs          # Atomic JSON load/save for devices & groups
```

## 4. Code Style
Idiomatic Rust 2021 with small pure functions for testable logic and explicit error handling:

```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, serde::Serialize)]
#[serde(rename_all = "lowercase")]
pub enum StatusLevel {
    Loading,
    Good,    // < 1000 ms (green)
    Warn,    // 1000–2000 ms (orange)
    Slow,    // > 2000 ms (red)
    Offline, // timeout / unreachable (red)
}

pub fn classify_rtt(rtt_ms: Option<f64>) -> StatusLevel {
    match rtt_ms {
        None => StatusLevel::Offline,
        Some(ms) if ms > 2000.0 => StatusLevel::Slow,
        Some(ms) if ms > 1000.0 => StatusLevel::Warn,
        Some(_) => StatusLevel::Good,
    }
}
```

## 5. Testing Strategy
- **Rust unit tests (`cargo test`):**
  - `models`: threshold classification (`<1000`, `1000–2000`, `>2000`, `None`), 30-sample ring buffer eviction, group ordering.
  - `pinger`: Windows (`time=14ms`, `time<1ms`, `Request timed out`, `Destination host unreachable`) and Linux (`time=14.2 ms`, 100% packet loss) output parsing without live network calls.
  - `storage`: atomic JSON save/load, corrupt/missing file recovery, round-trip device edits in a temp directory.
- **UI verification:**
  - Vanilla JS rendering and clipboard/form flows verified against the approved [docs/ux-prototype.html](docs/ux-prototype.html) behaviour and manual check in `cargo tauri dev`.

## 6. Boundaries
- **Always:**
  - Keep the tray icon static (never reflect offline/red devices on the tray icon).
  - Run pings continuously every 2.0s in background async tasks without blocking the UI.
  - Pair status colour with a distinct glyph (`●`, `▲`, `◆`, `✕`) and exact latency/`Offline` text.
  - Guard device deletion with an inline confirmation step.
- **Ask first:**
  - Adding frontend frameworks/bundlers (React, Vite, npm build steps) or extra Rust crates beyond Tauri v2, `tokio`, and `serde`.
  - Adding OS auto-start on login or signed installer distribution.
- **Never:**
  - Spawn visible console windows when pinging on Windows (`CREATE_NO_WINDOW` required).
  - Require admin/root privileges to ping.
  - Add TUI mode, toast/sound notifications, SSH/RDP launchers, or long-term database logging.

## 7. Success Criteria
1. Release binary starts into the Windows system tray with a static icon in `< 1 s`, uses `< 40 MB` RAM with 6 devices, and requires zero external runtime dependencies.
2. Clicking the tray icon opens the 380 px flyout anchored above the taskbar with 30-sample (~60s) ping history already populated.
3. Latency thresholds display accurately: `< 1000 ms` green (`●`), `1000–2000 ms` orange (`▲`), `> 2000 ms` red (`◆`), timeout/unreachable red (`✕ Offline`).
4. Clicking any device's IP copies it to the system clipboard and shows `✓ Copied` feedback for 1.5 s.
5. Adding, editing, regrouping, and deleting a device works inside the flyout and persists across app restarts.
6. `cargo test`, `cargo fmt --check`, and `cargo clippy -- -D warnings` pass with 0 errors.

## 8. Open Questions
1. Do you want to install Rust (`rustup`) on this machine next so we can scaffold and build the Tauri v2 app, or stop after initialising the repo for now?
