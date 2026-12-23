# UX Design: Ping Monitor

## 1. Users, Context & Top 3 Tasks
- **User:** Developer on Windows (primary) and Linux (secondary), monitoring 4–6 local/LAN devices (robots, VMs, servers) while coding or debugging.
- **Environment:** Desktop workstation, taskbar notification area (system tray), dark or light OS theme, mouse + keyboard.
- **Top 3 Tasks:**
  1. **Glance at device reachability & stability:** Click static tray icon → instantly read status (`<1s`, `1–2s`, `>2s`, `Offline`) and ~60s sparkline for all 4–6 grouped devices.
  2. **Copy a device IP address:** Click the IP/copy target on any row → IP is copied to clipboard with immediate visual + screen-reader feedback.
  3. **Maintain the IP + alias log:** Add, edit, regroup, or remove a device directly inside the flyout without opening external config files.
- **Always visible inside the flyout:** App title + live 2s pulse indicator, group headers, each device's alias, IP, status icon+colour, current latency/offline text, and 60s mini sparkline.

## 2. Information Hierarchy & Layout
- **Container:** 380 px wide × auto height (max 560 px, no scroll needed for 4–6 devices across 2–3 groups). Anchored bottom-right above the taskbar notification area, 12 px corner radius, subtle border + elevation shadow.
- **Dismiss behaviour:** Clicking outside or pressing `Esc` closes the flyout (like Windows Wi-Fi). A **Pin** toggle in the header keeps it open on top while debugging.
- **Hierarchy:** Status first → Copy IP action → Manage devices (`+ Add` / row `Edit`).

```text
┌───────────────────────────────────────────────┐
│  ● Ping Monitor  2s          [Pin]  [+ Add]   │  Header (44 px)
├───────────────────────────────────────────────┤
│  ▾ ROBOTS (2)                                 │  Collapsible group
│  ┌─────────────────────────────────────────┐  │
│  │ ● AGV-01          14 ms   ▁▂▁▁▂▁▁▂▁▁▁▂  │  │  Green (<1s)
│  │   192.168.1.42 [📋]                [✎]  │  │  One-click copy IP
│  ├─────────────────────────────────────────┤  │
│  │ ✕ AGV-02         Offline  ▁▁▁▁░░░░░░░░  │  │  Red (Offline)
│  │   192.168.1.43 [📋]                [✎]  │  │
│  └─────────────────────────────────────────┘  │
│  ▾ VMS & SERVERS (2)                          │
│  ┌─────────────────────────────────────────┐  │
│  │ ▲ Build-VM       1.38 s   ▁▂▁▂▄▅▄▅▄▅▆▅  │  │  Orange (1–2s)
│  │   10.0.0.18 [📋]                   [✎]  │  │
│  ├─────────────────────────────────────────┤  │
│  │ ◆ Lab-Server     2.41 s   ▁▂▃▅▇▇█▇███▇  │  │  Red (>2s)
│  │   10.0.0.5 [📋]                    [✎]  │  │
│  └─────────────────────────────────────────┘  │
├───────────────────────────────────────────────┤
│  3/4 online · pinging every 2s                │  Footer (32 px)
└───────────────────────────────────────────────┘
```

### Sparkline Design (72 × 22 px, 30 samples = 60s at 2s)
- **Bar chart (30 vertical bars, 2 px wide, 1 px gap):** Easier to scan per-sample drops than a thin polyline at 22 px height.
- **Scale:** Clamped `0–2500 ms` with subtle 1s and 2s reference ticks.
- **Per-bar colour:** Matches the sample's threshold (`<1000 ms` green, `1000–2000 ms` orange, `>2000 ms` red).
- **Timeout / Offline sample:** Rendered as a short 3 px red dashed/hollow bottom tick (not a full-height bar) so **powered-off / packet loss** is visually distinct from **high latency (>2s)**.

## 3. Complete State Table

| State | Visual Indicator (Never Colour-Only) | Text Label | Sparkline Behaviour |
|---|---|---|---|
| **Loading / Init** | Neutral hollow circle `○` | `Checking…` | Empty baseline track |
| **Empty (0 devices)** | Centered empty card with icon | `No devices yet` + primary `+ Add device` CTA | Hidden |
| **Normal (`< 1000 ms`)** | Green filled circle `●` | `<N> ms` (e.g. `14 ms`) | Green bars scaled to latency |
| **Warning (`1000–2000 ms`)** | Orange triangle `▲` | `<N.NN> s` (e.g. `1.38 s`) | Orange bars scaled to latency |
| **Slow / Error (`> 2000 ms`)** | Red diamond `◆` | `<N.NN> s` (e.g. `2.41 s`) | Full-height red bar |
| **Offline / Timeout** | Red cross `✕` (muted row text so powered-off devices don't scream) | `Offline` | 3 px red bottom tick |
| **Copied IP** | Copy icon swaps to checkmark `✓` for 1.5s | `Copied` pill + `aria-live="polite"` | Unchanged |
| **Add / Edit Form** | Inline drawer inside flyout (replaces list while open) | `Add device` / `Edit device` + inline validation | Background pings continue |
| **Delete Confirm** | Guarded inline confirm bar inside edit form | `Delete <Alias>? [Confirm] [Cancel]` | Background pings continue |

## 4. Visual Token Set (4/8 px Spacing Grid)

| Token | Dark Theme (Default) | Light Theme | Contrast Check (Text on Surface) |
|---|---|---|---|
| `--bg-flyout` | `#18181B` | `#F4F4F5` | — |
| `--bg-card` | `#242429` | `#FFFFFF` | — |
| `--bg-hover` | `#2E2E35` | `#F3F4F6` | — |
| `--border` | `#35353E` | `#E4E4E7` | — |
| `--text-primary` | `#F4F4F5` | `#111827` | 14.1:1 (dark) / 17.7:1 (light) |
| `--text-secondary` | `#A1A1AA` | `#4B5563` | 5.8:1 (dark) / 7.5:1 (light) |
| `--status-green` | `#4ADE80` | `#15803D` | 9.3:1 (dark) / 5.1:1 (light) |
| `--status-orange` | `#FB923C` | `#B45309` | 6.9:1 (dark) / 5.0:1 (light) |
| `--status-red` | `#F87171` | `#B91C1C` | 5.6:1 (dark) / 6.4:1 (light) |
| `--accent` | `#2563EB` | `#2563EB` | 5.17:1 with `#FFFFFF` text |

- **Typography:** System UI sans (`Segoe UI`, `Inter`, sans-serif) for labels (`13 px` alias, `11 px` uppercase group headers), monospace (`Cascadia Mono`, `Consolas`, monospace) for IPs and latencies (`12 px`, `font-variant-numeric: tabular-nums` so numbers never jitter every 2s).
- **Spacing:** `4 px` / `8 px` / `12 px` / `16 px` grid. Row height `52 px` (compact enough for 6 devices without scrolling, tall enough for comfortable hit targets).

## 5. Accessibility Notes (WCAG 2.2 AA)
- **No colour-only status:** Every threshold pairs colour + distinct geometric icon (`●`, `▲`, `◆`, `✕`) + exact text (`14 ms`, `1.38 s`, `2.41 s`, `Offline`).
- **Keyboard operable:** Full `Tab` navigation, `Enter`/`Space` to copy IP or toggle groups, `Esc` to close inline form or dismiss flyout. Visible 2 px focus ring (`--accent`).
- **Target sizes:** Header actions, copy IP button, and edit button are at least `28 × 28 px` (primary buttons `32 px` tall, exceeding WCAG 2.2 24×24 px minimum).
- **Reduced motion:** `@media (prefers-reduced-motion: reduce)` disables the live pulse animation and hover transitions.
- **Screen-reader feedback:** Copy action announces `"Copied <IP> for <Alias>"` via an `aria-live="polite"` region.

## 6. Open Questions
1. Do you want a quick "Pause ping" toggle per device (e.g. for a robot you know is powered off for a week), or is `Offline` muted styling enough?
2. Should clicking the whole IP text copy it directly, or only a small copy button next to the IP? (Prototype makes the whole IP pill clickable to copy.)
