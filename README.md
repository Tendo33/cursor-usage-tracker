<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/hero-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/hero-light.svg">
  <img alt="Cursor Usage Tracker" src="docs/assets/hero-light.svg" width="100%">
</picture>

<br/>

<p><strong>Keep your Cursor quota visible in the status bar with dual-track USD credit and legacy request detection, monospace hover breakdowns, and 2 GiB+ SQLite fallback.</strong></p>

<p>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/Version-1.1.5-14B8A6?style=flat-square&labelColor=18181B" alt="Version 1.1.5" /></a>
  <a href="package.json"><img src="https://img.shields.io/badge/Cursor_%7C_VS_Code-1.85%2B-27272A?style=flat-square&labelColor=18181B&logo=visualstudiocode&logoColor=E4E4E7" alt="Cursor | VS Code 1.85+" /></a>
  <a href="src"><img src="https://img.shields.io/badge/TypeScript-5.3-27272A?style=flat-square&labelColor=18181B&logo=typescript&logoColor=E4E4E7" alt="TypeScript" /></a>
  <a href="#architecture"><img src="https://img.shields.io/badge/SQLite-2GiB%2B_fallback-27272A?style=flat-square&labelColor=18181B&logo=sqlite&logoColor=E4E4E7" alt="2GiB+ SQLite Fallback" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-3F3F46?style=flat-square&labelColor=18181B" alt="License MIT" /></a>
</p>

<p>
  <a href="#quick-start">Quick Start</a> &nbsp;&middot;&nbsp;
  <a href="#capabilities">Capabilities</a> &nbsp;&middot;&nbsp;
  <a href="#architecture">Architecture</a> &nbsp;&middot;&nbsp;
  <a href="#reference">Reference</a>
</p>

<sub><a href="README_en.md">简体中文</a> &nbsp;·&nbsp; <strong>English</strong></sub>

</div>

---

> [!IMPORTANT]
> This is an **unofficial** extension. Everything runs locally on your machine with no intermediary server: it reads your local Cursor session files and queries Cursor's own endpoints directly (`GET /api/usage`, `POST .../GetCurrentPeriodUsage`, and `GET /api/auth/stripe`).

## Capabilities

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>01 · Dual-Track Auto Detection</h3>
      Automatically detects whether your account runs on legacy request counts (500 / 2000 req/mo) or USD credit (Free, Pro, Pro+, Ultra, Team) using a legacy-first strategy. When Cursor returns <code>apiPercentUsed</code>, the status bar defaults to the API rail.
    </td>
    <td width="50%" valign="top">
      <h3>02 · Status Bar & Hover Card</h3>
      Choose from 4 templates (<code>percent</code>, <code>amount</code>, <code>amount_with_reset</code>, <code>amount_with_plan</code>) with configurable green/yellow/red thresholds. Hover for monospace 24-char ASCII bars (Total / Auto + Composer / API) and the <code>Renews</code> cycle end date.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>03 · Single-Flight Refresh & Resilience</h3>
      Single-flight refresh preserves the previous reading while fetching and enforces a 30-second minimum interval. Queries all three endpoints in parallel, retries transient network errors and 401 token caches, and marks partial data with a trailing <code>…</code>.
    </td>
    <td width="50%" valign="top">
      <h3>04 · 2 GiB+ SQLite Fallback</h3>
      Reads <code>cursorAuth/accessToken</code> from <code>state.vscdb</code> via in-memory <code>sql.js</code>, and automatically falls back to local Python <code>sqlite3</code> whenever Node.js hits <code>ERR_FS_FILE_TOO_LARGE</code> on databases at or above 2 GiB.
    </td>
  </tr>
</table>

<div align="center">
  <img src="docs/screenshots/main-status-bar.png" alt="Status bar showing 49/500 used with progress bar and hover card displaying token usage and reset date" width="320">
  <br/>
  <sub>Status bar indicator with traffic-light level and compact hover breakdown</sub>
</div>

### Supported Plans

| Billing Track | Plan | Typical Status Bar (`amount`) | Notes |
| --- | --- | --- | --- |
| Request count (legacy) | Legacy Pro / Business | `🟢 0/500` · `🟡 1200/2000` | Selected automatically when `maxRequestUsage > 0` |
| USD credit | Free | `🔵 Free` | No fixed included dollar cap |
| USD credit | Pro / Pro+ / Team | `🟢 $0.00/$20` · `🟢 $0.00/$70` | Uses total used when no API split is present |
| USD credit | Ultra (`$400` included) | `🔴 $344.00/$400` (API 86%) or `🟢 $42.30/$400` | Prefers `apiPercentUsed` when returned by Cursor |

> [!NOTE]
> When `apiPercentUsed` is present, the displayed API dollar figure is `included_limit × (apiPercentUsed / 100)` against the same included pool cap, and traffic-light thresholds (`cautionThreshold` / `warningThreshold`) evaluate that same percentage. Enterprise accounts requiring an Admin API Key are not supported.

---

## Quick Start

### Install from VSIX

```bash
git clone https://github.com/Tendo33/cursor-usage-tracker.git
cd cursor-usage-tracker
npm install
npm run compile
npm run package
```

This builds `cursor-usage-tracker-1.1.5.vsix` in the repository root. Install it inside Cursor or VS Code:

1. Open the Command Palette (`Cmd+Shift+P` on macOS, `Ctrl+Shift+P` on Windows/Linux).
2. Run `Extensions: Install from VSIX...` and select the generated `.vsix` file.
3. Reload the window if prompted.

### Run in Development Mode

```bash
npm install
npm run compile
```

Press `F5` in Cursor or VS Code to launch an Extension Development Host.

> [!TIP]
> Click the status bar item directly at any time to trigger a manual refresh (`cursor-usage-tracker.refresh`), or open the Command Palette and run `cursor-usage-tracker.showLogs` to inspect lookup and API logs.

---

## Architecture

On `onStartupFinished`, the extension locates your local `user_*` identifier, reads `cursorAuth/accessToken` from `state.vscdb` (falling back to Python `sqlite3` past 2 GiB), queries all three Cursor endpoints in parallel, and merges the responses into one `AccountSnapshot`.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#18181B', 'primaryTextColor': '#F4F4F5', 'primaryBorderColor': '#3F3F46', 'lineColor': '#71717A', 'secondaryColor': '#27272A', 'tertiaryColor': '#09090B', 'fontFamily': 'ui-sans-serif, system-ui, sans-serif'}}}%%
flowchart LR
    A["Local User ID<br/>sentry/*.json or storage.json"] --> B["Access Token<br/>state.vscdb (sql.js / Python 2GiB+)"]
    B --> C["Parallel Cursor APIs<br/>legacy · period usage · stripe"]
    C --> D["AccountSnapshot<br/>legacy-first + API rail"]
    D --> E["Status Bar & Hover Card<br/>4 templates + 24-char bars"]

    classDef surface fill:#18181B,stroke:#3F3F46,color:#F4F4F5,stroke-width:1.2px
    classDef accent fill:#14B8A6,stroke:#14B8A6,color:#09090B,stroke-width:1.4px
    class A,B,C,E surface
    class D accent
```

---

## Reference

### Configuration

| Setting | Type | Default | Description |
| --- | --- | --- | --- |
| `cursorUsageTracker.refreshInterval` | `number` | `300` | Auto-refresh interval in seconds (minimum `30`, normalized automatically) |
| `cursorUsageTracker.showInStatusBar` | `boolean` | `true` | Toggle visibility of the status bar indicator |
| `cursorUsageTracker.statusBarFormat` | `string` | `amount` | Template: `percent` \| `amount` \| `amount_with_reset` \| `amount_with_plan` |
| `cursorUsageTracker.cautionThreshold` | `number` | `40` | Yellow traffic-light threshold (`0`–`100`, clamped `<= warningThreshold`) |
| `cursorUsageTracker.warningThreshold` | `number` | `70` | Red traffic-light threshold (`0`–`100`) |
| `cursorUsageTracker.showOverLimitToast` | `boolean` | `false` | Show a notification when usage exceeds the limit |

```json
{
  "cursorUsageTracker.refreshInterval": 180,
  "cursorUsageTracker.showInStatusBar": true,
  "cursorUsageTracker.statusBarFormat": "amount_with_plan",
  "cursorUsageTracker.cautionThreshold": 50,
  "cursorUsageTracker.warningThreshold": 80,
  "cursorUsageTracker.showOverLimitToast": false
}
```

<details>
<summary><strong>Status Bar Formats, States & Hover Card Details</strong></summary>

### Display Templates

- `percent` — percentage only (`🟢 11%` or `🔴 86%`; uses API % when present on USD accounts, else total %)
- `amount` (default) — dollars or requests (`🟢 $42.30/$400`, `🔴 $344.00/$400`, or legacy `🟢 0/500`)
- `amount_with_reset` — `amount` plus reset countdown (`🟢 $42.30/$400 ·7d`)
- `amount_with_plan` — `amount` plus plan label (`🟢 Ultra $42.30/$400`)

### Common Indicators

- `$(sync~spin) Loading...` — initial fetch in progress (subsequent refreshes keep the previous reading visible)
- `$(warning) No ID` — no local `user_*` identifier found
- `$(warning) Re-login` — session expired (401 remained after clearing cached token)
- `$(warning) Network` — all upstream requests failed
- Trailing ` …` — partial snapshot (some endpoints failed while others succeeded)

### Hover Card Contents

- Plan name and subscription status (`active` / `trialing` / `cancelled` / `past_due`)
- **USD credit**: monospace `text` block showing **Included pool** (`$used / $cap`, total %) plus padded **Total / Auto + Composer / API** 24-char ASCII bars (`—` when a split is absent), followed by **Renews** (cycle end date only)
- **Legacy request count**: used / max / percent + 24-char progress bar and **Renews** cycle end date
- Prepaid balance (when negative Stripe `customerBalance` is present) and active warnings (`over_limit`, `payment_failed`, `pending_cancellation`, `trialing`)

</details>

<details>
<summary><strong>Local Storage Paths & Python Fallback Order</strong></summary>

### User ID Lookup (Sentry first, then legacy storage)

- **Windows**: `%APPDATA%\Cursor\sentry\scope_v3.json`, `%APPDATA%\Cursor\sentry\session.json`, fallback `%APPDATA%\Cursor\User\globalStorage\storage.json`
- **macOS**: `~/Library/Application Support/Cursor/sentry/*.json`
- **Linux**: `~/.config/Cursor/sentry/*.json`

### Access Token Lookup (`state.vscdb`)

- **Windows**: `%APPDATA%\Cursor\User\globalStorage\state.vscdb`
- **macOS**: `~/Library/Application Support/Cursor/User/globalStorage/state.vscdb`
- **Linux**: `~/.config/Cursor/User/globalStorage/state.vscdb`

### 2 GiB+ SQLite Fallback

When `state.vscdb` exceeds Node.js's 2 GiB `readFileSync` ceiling, the extension invokes a local Python interpreter with built-in `sqlite3`:

- **Windows**: `python` → `py` → `python3`
- **macOS / Linux**: `python3` → `python`

</details>

<details>
<summary><strong>Troubleshooting</strong></summary>

- **Shows `No ID`**: Cursor is not signed in on this machine, your installation uses a custom data path, or local `sentry` / `storage.json` files lack a `user_*` record. Run `cursor-usage-tracker.showLogs` from the Command Palette to inspect each path checked.
- **Shows `Re-login` or `Network`**: Your Cursor session expired (sign back into Cursor and click the status bar to refresh), `state.vscdb` could not be read, or Cursor's upstream endpoints returned an error.
- **2 GiB+ fallback fails**: Ensure `python3` (macOS/Linux) or `python` / `py` (Windows) is available on `PATH`, then click the status bar to refresh.

</details>

<details>
<summary><strong>Project Structure, Development & Changelog</strong></summary>

```text
cursor-usage-tracker/
├── src/
│   ├── extension.ts        # VS Code entry point, status bar, single-flight scheduler
│   ├── auth.ts             # userId / accessToken / cookie extraction + 2 GiB+ fallback
│   ├── cursorApi.ts        # 3 parallel Cursor API clients + retry + mergeIntoSnapshot
│   ├── render.ts           # pure status-bar & hover formatters (dual model × 4 templates)
│   └── types.ts            # AccountSnapshot & API payload types
├── tests/                  # 42 unit & fixture-driven regression tests
├── assets/                 # extension icon (referenced by package.json)
└── docs/
    ├── assets/             # dual-theme hero banners
    └── screenshots/        # status bar screenshot
```

```bash
npm install
npm run compile         # build extension bundle via esbuild
npm run watch           # rebuild on file changes
npm test                # compile tests (tsc) + run 42 Node.js unit tests
npm run package         # package .vsix via vsce
```

See [CHANGELOG.md](CHANGELOG.md) for the complete version history.

</details>

---

<div align="center">
  <sub>Licensed under <a href="LICENSE">MIT</a> &nbsp;·&nbsp; Built by <a href="https://github.com/Tendo33">Simon Sun (@Tendo33)</a></sub>
</div>
