# Ping Monitor

A lightweight system-tray flyout widget (Windows first, Linux-compatible) for monitoring 4–6 grouped developer devices (robots, VMs, servers) at a glance and keeping a quick alias-to-IP directory with one-click copy.

## Features (Planned)
- **Static system-tray icon** opening a compact 380 px taskbar flyout (no false-alarm badges from powered-off devices).
- **Continuous background ICMP pings** every 2 seconds with a 30-sample (~60s) mini sparkline per device.
- **Colour + glyph + text status:** `< 1s` green (`●`), `1–2s` orange (`▲`), `> 2s` red (`◆`), timeout/offline red (`✕ Offline`).
- **One-click IP copy** with instant confirmation so the widget doubles as an alias-to-IP log.
- **Inline device & group management** (add, edit, regroup, delete with confirmation) stored in a local JSON config.

## Architecture
Built with **Tauri v2** (Rust backend + vanilla HTML/CSS/JS frontend, no JS bundler) for a single standalone binary with zero runtime dependencies.

## Docs
- [SPEC.md](SPEC.md) — Technical specification, structure, commands, and success criteria.
- [docs/intent/ping-monitor.md](docs/intent/ping-monitor.md) — Confirmed product intent and out-of-scope list.
- [docs/ux-design.md](docs/ux-design.md) — Flyout UX specification, states, tokens, and WCAG 2.2 notes.
- [docs/ux-prototype.html](docs/ux-prototype.html) — Interactive HTML/CSS/JS flyout prototype.
