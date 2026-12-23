# Intent: Ping Monitor

Confirmed via requirements interview.

- **Outcome:** A lightweight system-tray flyout widget (anchored to the taskbar notification area like the Windows Wi-Fi popup) with a static tray icon that continuously pings 4–6 grouped devices (Robots, VMs, Servers, etc.) every 2 seconds in the background. Displays each device's alias, IP/host, live status (`< 1s` green, `1–2s` orange, `> 2s` or offline red), ~60s mini latency sparkline, one-click IP copy, and inline add/edit/delete.
- **User:** Developer monitoring active dev/robot/VM connections and looking up device IPs quickly.
- **Why now:** Need one glanceable place to check device reachability and keep an alias-to-IP directory without juggling terminals or browser tabs.
- **Success criteria:**
  1. Click static tray icon → flyout opens immediately with the last ~60 seconds of ping history already populated.
  2. All 4–6 devices across groups are visible at a glance with no scrolling.
  3. One click copies any device's IP/host to the clipboard with instant confirmation.
  4. Devices and groups can be added, edited, and deleted directly inside the popup.
- **Constraints:**
  - Windows first, Linux-compatible architecture.
  - Very lightweight (minimal RAM/CPU, fast startup).
  - Static tray icon (no dynamic badge/colour) so intentionally powered-off devices do not cause false alarms.
- **Out of scope:**
  - Terminal UI (TUI).
  - Dynamic/coloured tray badges, toast notifications, or sound alerts.
  - SSH/RDP/browser launcher actions.
  - Long-term database logging or CSV export.
  - Scaling to 50+ devices (search, filter, pagination).
