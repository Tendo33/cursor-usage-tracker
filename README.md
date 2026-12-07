<div align="center">

<img src="docs/assets/hero.webp" alt="Cursor Usage Tracker" width="100%" />

<br />

<h3>Live Cursor quota telemetry in your status bar — dual-track USD credit and legacy request detection, monospace hover bars, and 2 GiB+ SQLite fallback.</h3>

<p>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/Version-1.1.5-14B8A6?style=flat&labelColor=0D1117" alt="Version 1.1.5" /></a>
  <a href="package.json"><img src="https://img.shields.io/badge/Cursor_%7C_VS_Code-1.85%2B-1F2937?style=flat&labelColor=0D1117&logo=visualstudiocode&logoColor=E5E7EB" alt="Cursor | VS Code 1.85+" /></a>
  <a href="src"><img src="https://img.shields.io/badge/TypeScript-5.3-1F2937?style=flat&labelColor=0D1117&logo=typescript&logoColor=E5E7EB" alt="TypeScript" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-1F2937?style=flat&labelColor=0D1117" alt="License MIT" /></a>
</p>

<p>
  <a href="#quick-start">Quick Start</a> &nbsp;·&nbsp;
  <a href="#highlights">Highlights</a> &nbsp;·&nbsp;
  <a href="#architecture">Architecture</a> &nbsp;·&nbsp;
  <a href="#reference">Reference</a>
</p>

<sub><strong>English</strong> &nbsp;/&nbsp; <a href="README_en.md">简体中文</a></sub>

<br />

<img src="docs/assets/showcase.webp" alt="Cursor Usage Tracker Status Bar Showcase" width="100%" />

</div>

> [!IMPORTANT]
> This is an **unofficial** extension. Everything runs locally on your machine with no intermediary server: it reads your local Cursor session files and queries Cursor's own endpoints directly (`GET /api/usage`, `POST .../GetCurrentPeriodUsage`, and `GET /api/auth/stripe`).

## Highlights

- **Dual-track billing auto-detection** — Detects whether your account runs on legacy request counts (500 / 2000 req/mo) or USD credit (Free, Pro, Pro+, Ultra, Team) using a legacy-first strategy. When Cursor returns `apiPercentUsed`, the status bar defaults to the API rail.
- **Status bar templates & hover breakdown** — Choose from 4 display templates (`percent`, `amount`, `amount_with_reset`, `amount_with_plan`) with configurable green/yellow/red thresholds. Hover for monospace 24-char ASCII bars (`Total` / `Auto + Composer` / `API`) and the `Renews` cycle end date.
- **Single-flight refresh & fault tolerance** — Single-flight refresh preserves the previous reading while fetching and enforces a 30-second minimum interval. Queries all three endpoints in parallel, retries transient network errors and 401 token caches, and marks partial snapshots with a trailing `…`.
- **2 GiB+ SQLite fallback** — Reads `cursorAuth/accessToken` from `state.vscdb` via in-memory `sql.js`, and automatically falls back to local Python `sqlite3` whenever Node.js hits `ERR_FS_FILE_TOO_LARGE` on databases at or above 2 GiB.

### Supported Plans

| Billing Track | Plan | Typical Status Bar (`amount`) | Notes |
| --- | --- | --- | --- |
| Request count (legacy) | Legacy Pro / Business | `🟢 0/500` · `🟡 1200/2000` | Selected automatically when `maxRequestUsage > 0` |
| USD credit | Free | `🔵 Free` | No fixed included dollar cap |
| USD credit | Pro / Pro+ / Team | `🟢 $0.00/$20` · `🟢 $0.00/$70` | Uses total used when no API split is present |
| USD credit | Ultra (`$400` included) | `🔴 $344.00/$400` (API 86%) or `🟢 $42.30/$400` | Prefers `apiPercentUsed` when returned by Cursor |

> [!NOTE]
> When `apiPercentUsed` is present, the displayed API dollar figure is `included_limit × (apiPercentUsed / 100)` against the same included pool cap, and traffic-light thresholds (`cautionThreshold` / `warningThreshold`) evaluate that same percentage. Enterprise accounts requiring an Admin API Key are not supported.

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

Press `F5` in Cursor or VS Code to launch an Extension Development Host. Click the status bar item at any time for a manual refresh (`cursor-usage-tracker.refresh`), or run `cursor-usage-tracker.showLogs` from the Command Palette to inspect lookup paths and API responses.

## Architecture

On `onStartupFinished`, the extension locates your local `user_*` identifier, reads `cursorAuth/accessToken` from `state.vscdb` (falling back to Python `sqlite3` past 2 GiB), queries all three Cursor endpoints in parallel, and merges the responses into one `AccountSnapshot`.

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#111827', 'primaryTextColor': '#F9FAFB', 'primaryBorderColor': '#374151', 'lineColor': '#6B7280', 'secondaryColor': '#1F2937', 'tertiaryColor': '#0D1117', 'fontFamily': 'ui-sans-serif, system-ui, sans-serif'}}}%%
flowchart LR
    A["Local User ID<br/>sentry/*.json or storage.json"] --> B["Access Token<br/>state.vscdb (sql.js / Python 2GiB+)"]
    B --> C["Parallel Cursor APIs<br/>legacy · period usage · stripe"]
    C --> D["AccountSnapshot<br/>legacy-first + API rail"]
    D --> E["Status Bar & Hover Card<br/>4 templates + 24-char bars"]

    classDef surface fill:#111827,stroke:#374151,color:#F9FAFB,stroke-width:1.2px
    classDef accent fill:#14B8A6,stroke:#14B8A6,color:#0D1117,stroke-width:1.4px
    class A,B,C,E surface
    class D accent
```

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
<summary><strong>Display Templates, Status States &amp; Hover Card Details</strong></summary>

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
<summary><strong>Local Storage Paths, Troubleshooting &amp; Development</strong></summary>

### User ID Lookup (Sentry first, then legacy storage)

- **Windows**: `%APPDATA%\Cursor\sentry\scope_v3.json`, `%APPDATA%\Cursor\sentry\session.json`, fallback `%APPDATA%\Cursor\User\globalStorage\storage.json`
- **macOS**: `~/Library/Application Support/Cursor/sentry/*.json`
- **Linux**: `~/.config/Cursor/sentry/*.json`

### Access Token Lookup (`state.vscdb`) &amp; 2 GiB+ Fallback

- **Windows**: `%APPDATA%\Cursor\User\globalStorage\state.vscdb` (Python fallback: `python` → `py` → `python3`)
- **macOS**: `~/Library/Application Support/Cursor/User/globalStorage/state.vscdb` (Python fallback: `python3` → `python`)
- **Linux**: `~/.config/Cursor/User/globalStorage/state.vscdb` (Python fallback: `python3` → `python`)

When `state.vscdb` exceeds Node.js's 2 GiB `readFileSync` ceiling, the extension invokes a local Python interpreter with built-in `sqlite3`.

### Troubleshooting

- **Shows `No ID`**: Cursor is not signed in on this machine, your installation uses a custom data path, or local `sentry` / `storage.json` files lack a `user_*` record. Run `cursor-usage-tracker.showLogs` from the Command Palette to inspect each path checked.
- **Shows `Re-login` or `Network`**: Your Cursor session expired (sign back into Cursor and click the status bar to refresh), `state.vscdb` could not be read, or Cursor's upstream endpoints returned an error.
- **2 GiB+ fallback fails**: Ensure `python3` (macOS/Linux) or `python` / `py` (Windows) is available on `PATH`, then click the status bar to refresh.

### Project Structure &amp; Development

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
    ├── assets/             # hero banner and showcase visuals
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
