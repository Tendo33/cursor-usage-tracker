<div align="center">

# Cursor Usage Tracker

**See how much of your Cursor quota is left, right in the status bar.**

Read the number at a glance, hover for the breakdown, and stop guessing how close you are to the monthly limit.

[![Version](https://img.shields.io/badge/Version-1.1.5-16A34A?style=flat-square)](package.json)
[![Platform](https://img.shields.io/badge/Cursor_%7C_VS_Code-1.85%2B-2563EB?style=flat-square&logo=visualstudiocode&logoColor=white)](package.json)
[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)](src)
[![SQLite](https://img.shields.io/badge/sql.js-2GiB%2B_fallback-7C3AED?style=flat-square&logo=sqlite&logoColor=white)](src)
[![License](https://img.shields.io/badge/License-MIT-2EA043?style=flat-square)](LICENSE)

[Quick start](#quick-start) · [How it works](#how-it-works) · [Configuration](#configuration) · [Troubleshooting](#troubleshooting)

<sub>[中文](README_en.md) · English</sub>

<img src="docs/screenshots/main-status-bar.png" alt="The status bar showing 49/500 used with a progress bar, and the hover card with tokens and the reset date" width="300">

</div>

---

This project is for people who use Cursor heavily and keep checking whether they still have room in the month. Instead of opening logs, guessing, or waiting until requests start failing, you get a status bar indicator such as `🟢 120/500`, plus a hover card with requests, token usage, and the next reset date.

> [!IMPORTANT]
> This extension is not an official Cursor integration. It reads local Cursor data on your machine, then requests usage from Cursor endpoints (legacy `GET https://cursor.com/api/usage`, newer `POST https://api2.cursor.sh/.../GetCurrentPeriodUsage`, plus `GET https://cursor.com/api/auth/stripe` for plan metadata).

## Why this exists

Cursor users usually notice quota problems too late. By the time you realize something is off, you are already close to the limit or out of it. This extension keeps the number visible where it belongs: in the editor, all the time, without asking you to dig through config files or browser tabs.

It is also built for the less pleasant edge case that shows up on long-lived machines: oversized `state.vscdb` files. Starting with `1.0.2`, the extension can fall back to Python's `sqlite3` when Node.js hits the `ERR_FS_FILE_TOO_LARGE` limit on databases at or above 2 GiB.

## Highlights

- Status bar usage indicator with traffic-light levels
- Hover tooltip with usage breakdown, reset time, and (for USD) Total / Auto / API bar lines
- Automatic refresh every 5 minutes by default
- Local user ID discovery across Windows, macOS, and Linux paths
- Automatic access token lookup from Cursor's SQLite storage
- Large database fallback for `state.vscdb >= 2 GiB`
- Simple settings, no extra service or dashboard required

## Supported Plans (Dual Track)

This extension automatically detects which Cursor billing model your account is on and displays accordingly:

### Request Count Model (legacy, 500/2000 req/month)

| Plan | Example |
|---|---|
| Legacy Pro | `🟢 0/500` |
| Legacy Business | `🟡 1200/2000` |

### USD Credit Model (new accounts, migrated late 2025)

| Plan | Example (status bar `amount`, typical) |
|---|---|
| Free | `🔵 Free` |
| Pro ($20/mo) | `🟢 $0.00/$20` (total; no API split in payload → same as before) |
| Pro+ ($60/mo, $70 included) | `🟢 $0.00/$70` |
| Ultra ($200/mo, $400 included) | With **API split** from Cursor: e.g. `🔴 $344.00/$400` when API usage is **86%** (traffic light uses **API %**). Without `apiPercentUsed`, falls back to **total** (e.g. `🟢 $42.30/$400` at ~11% total). |
| Team member (personal view) | `🟢 $0.00/$XX` |

> "Legacy-first" strategy: if the legacy API still returns valid request counts (`maxRequestUsage > 0`), the extension prefers the request-count display; otherwise it falls back to USD credit. Existing users see zero behavior change.

> **API dollar amount** on the status bar is `included_limit × (apiPercentUsed / 100)` when Cursor sends `apiPercentUsed`. It is a **linear attribution to the same included cap** as the denominator, not a separate invoice line—use the dashboard for billing detail if numbers diverge slightly.

> Data comes from the same internal endpoints as the Cursor web dashboard. They are unofficial and subject to change.

## Status Bar Formats

Configure `cursorUsageTracker.statusBarFormat` (4 templates):

- `percent` — percentage only. USD: **API %** when `apiPercentUsed` exists, otherwise **total %** (e.g. `🟢 11%` or `🔴 86%`)
- `amount` (default) — dollar amount or request count. USD: **API-attributed dollars / same included cap** when API split exists; otherwise **total used / cap** (e.g. `🟢 $42.30/$400`, legacy `🟢 0/500`)
- `amount_with_reset` — same as `amount` plus reset countdown (`🟢 $42.30/$400 ·7d`)
- `amount_with_plan` — same as `amount` plus plan name (`🟢 Ultra $42.30/$400`)

Traffic-light thresholds (`cautionThreshold` / `warningThreshold`) apply to the **same percentage** shown in the status bar (API % when API split is present, else total %).

## Quick start

### Option 1: install from VSIX

Build the extension:

```bash
npm install
npm run compile
npm run package
```

This generates a file like `cursor-usage-tracker-1.1.5.vsix` in the project root.

Then install it in Cursor or VS Code:

1. Open the command palette with `Ctrl+Shift+P` on Windows/Linux or `Cmd+Shift+P` on macOS.
2. Run `Extensions: Install from VSIX...`.
3. Select the generated `.vsix` file.
4. Restart the editor if needed.

### Option 2: run in development mode

```bash
git clone https://github.com/Tendo33/cursor-usage-tracker.git
cd cursor-usage-tracker
npm install
npm run compile
```

Then press `F5` in VS Code or Cursor to launch an Extension Development Host.

## What you will see

After the extension starts, the status bar may show one of the following states:

**Legacy accounts (request count model):**

- `🟢 120/500`: low usage
- `🟡 260/500`: medium usage
- `🔴 410/500`: high usage

**New accounts (USD credit model):**

- `🟢 $42.30/$400`: Ultra (or similar) when only **total** breakdown is available—same style as before
- `🔴 $344.00/$400`: Ultra when Cursor sends **API** usage (e.g. 86% of the included pool—red if above your `warningThreshold`)
- `🟡 $14.00/$20`: Pro user approaching caution (total-based if no API split)
- `🔴 $18.00/$20`: Pro user near warning
- `🔵 Free`: Free tier (no fixed limit)

**Common states:**

- `$(sync~spin) Loading...`: fetching data
- `$(warning) No ID`: user ID could not be found locally
- `$(warning) Re-login`: session expired, please log into Cursor again
- `$(warning) Network`: all APIs failed, check the logs
- Trailing ` …`: some endpoints failed but other data is still rendered

Hovering the item shows a compact summary with:

- Plan name + subscription status (active / trialing / cancelled / past_due)
- **USD credit:** monospace `text` block with **Included pool** (`$used / $cap`, **total %**) when a cap exists, then **Total / Auto + Composer / API** (padded titles + 24-char ASCII bars). Missing split fields show `—` on the bar line. **Renews:** cycle end date only (no range or day countdown).
- **Legacy request count:** used / max / percent + one progress bar; **Renews:** cycle end date only
- Prepaid balance (if any)
- Warnings (over_limit / payment_failed / pending_cancellation / trialing)

## Configuration

| Setting | Type | Default | Description |
| --- | --- | --- | --- |
| `cursorUsageTracker.refreshInterval` | `number` | `300` | Auto refresh interval in seconds |
| `cursorUsageTracker.showInStatusBar` | `boolean` | `true` | Whether to show the indicator in the status bar |
| `cursorUsageTracker.statusBarFormat` | `string` | `amount` | Status bar template, one of `percent` / `amount` / `amount_with_reset` / `amount_with_plan` |
| `cursorUsageTracker.cautionThreshold` | `number` | `40` | Caution threshold in percent; usage at or above shows yellow |
| `cursorUsageTracker.warningThreshold` | `number` | `70` | Warning threshold in percent; usage at or above shows red |
| `cursorUsageTracker.showOverLimitToast` | `boolean` | `false` | Show a system toast when usage exceeds the limit (off by default) |

Example:

```json
{
  "cursorUsageTracker.refreshInterval": 180,
  "cursorUsageTracker.showInStatusBar": true,
  "cursorUsageTracker.statusBarFormat": "amount_with_plan",
  "cursorUsageTracker.cautionThreshold": 50,
  "cursorUsageTracker.warningThreshold": 80,
  "cursorUsageTracker.showOverLimitToast": true
}
```

## How it works

The extension does three things:

1. It finds your Cursor user ID in local storage, checking the newer `sentry` paths first.
2. It reads `cursorAuth/accessToken` from Cursor's `state.vscdb`.
3. It requests legacy usage, current-period usage (USD / limits / API–Auto split) and Stripe membership **in parallel**, then merges them into one snapshot for the status bar and the hover card.

Everything happens on your machine: the extension reads your local Cursor session, asks Cursor for the numbers, and renders one snapshot. There is no server of ours in the path.

```mermaid
flowchart LR
    A[Extension activates<br/>onStartupFinished] --> B{sentry path has<br/>the user ID?}
    B -->|yes| C[Read user ID<br/>from sentry/*.json]
    B -->|no| D[Fall back to<br/>storage.json]
    C --> E[(Read accessToken<br/>from state.vscdb)]
    D --> E
    E --> F{Database over 2 GiB?}
    F -->|no| G[sql.js in memory]
    F -->|yes| H[Python sqlite3<br/>fallback]
    G --> I[Cursor endpoints in parallel<br/>legacy usage + period usage + stripe]
    H --> I
    I --> J[Merge into one snapshot<br/>plan, used, cap, reset]
    J --> K[Status bar<br/>🟢 49/500]
    J --> L[Hover card<br/>breakdown + reset date]

    classDef client fill:#3B82F6,stroke:#2563EB,color:#fff,stroke-width:2px
    classDef service fill:#10B981,stroke:#059669,color:#fff,stroke-width:2px
    classDef data fill:#8B5CF6,stroke:#7C3AED,color:#fff,stroke-width:2px
    classDef choice fill:#F59E0B,stroke:#D97706,color:#fff,stroke-width:2px
    classDef external fill:#F43F5E,stroke:#E11D48,color:#fff,stroke-width:2px

    class A,K,L client
    class C,D,E,G,H,J service
    class F choice
    class I external
```

Request shape:

```text
GET https://cursor.com/api/usage?user={userId}
Cookie: WorkosCursorSessionToken={userId}%3A%3A{accessToken}
```

For normal-sized databases, the extension uses `sql.js`. If the SQLite file is too large for `readFileSync`, it automatically falls back to Python:

- Windows: tries `python`, then `py`, then `python3`
- macOS / Linux: tries `python3`, then `python`

## Storage paths

### User ID lookup

- Windows: `%APPDATA%\Cursor\sentry\scope_v3.json`
- Windows: `%APPDATA%\Cursor\sentry\session.json`
- Windows legacy: `%APPDATA%\Cursor\User\globalStorage\storage.json`
- macOS: `~/Library/Application Support/Cursor/sentry/*.json`
- Linux: `~/.config/Cursor/sentry/*.json`

### Access token lookup

- Windows: `%APPDATA%\Cursor\User\globalStorage\state.vscdb`
- macOS: `~/Library/Application Support/Cursor/User/globalStorage/state.vscdb`
- Linux: `~/.config/Cursor/User/globalStorage/state.vscdb`

## Troubleshooting

### It shows `No ID`

The extension could not find a valid `user_*` identifier in local Cursor data. In practice, this usually means one of three things:

- Cursor has not completed login on this machine
- the storage path changed in your installation
- the local files exist but do not contain the expected user record

Open the command palette and run the extension's log-view command to inspect the lookup process.

### It shows `Failed`

That means the usage request did not come back with usable data. Common reasons include:

- the access token could not be read from `state.vscdb`
- the local token is stale and refresh did not recover it
- the request format or upstream response changed

### Large database fallback does not work

If your `state.vscdb` is 2 GiB or larger, the extension relies on a local Python interpreter for fallback access. Make sure one of these commands is available on your machine:

- `python`
- `py`
- `python3`

If none of them exists, install Python 3 and refresh again.

## Project structure

```text
cursor-usage-tracker/
├── README.md / README_CN.md / CHANGELOG.md
├── src/
│   ├── extension.ts        # vscode entry: status bar + config + scheduler
│   ├── auth.ts             # userId / accessToken / cookie extraction
│   ├── cursorApi.ts        # 3 API clients + retry + mergeIntoSnapshot
│   ├── render.ts           # pure status-bar render (dual model × 4 templates)
│   ├── types.ts            # AccountSnapshot etc. type definitions
│   └── sql.js.d.ts
├── tests/
│   ├── auth.test.js
│   ├── cursorApi.{legacy,fetch,stripe,retry}.test.js
│   ├── render.test.js
│   └── fixtures/           # USD + legacy account samples
├── out/                    # esbuild output
├── out-tests/              # tsc test output
├── esbuild.mjs
├── tsconfig.json / tsconfig.test.json
├── package.json
├── assets/                 # extension icon (referenced by package.json)
└── docs/
    └── screenshots/        # README screenshots
```

## Development

Useful commands:

```bash
npm install
npm run compile         # build extension via esbuild
npm run watch           # rebuild on change
npm test                # compile + run unit tests (40 tests)
npm run package         # produce .vsix
```

## Changelog

### 1.1.5

- **Fix:** Keep the last usage value while a refresh is in flight, make the status bar click refresh, and dispose the configuration listener.
- **Fix:** Enforce a 30-second minimum refresh interval and normalize thresholds.
- **Fix:** Single-flight usage refresh, and surface refresh errors.
- **Deps:** Security bumps for uuid, @azure/identity, esbuild, @vscode/vsce, minimatch, tmp, brace-expansion, and undici.

### 1.1.4

- **Change:** Tooltip polish—remove billing-model footer; **Renews** shows cycle end date only; USD usage in a monospace `text` block with **24-char** bars and padded row labels; legacy tooltip uses the same bar width and **Renews** line.
- **Docs:** README / README_CN updated for the new hover layout.

### 1.1.3

- **Change:** When `apiPercentUsed` is present, the status bar **defaults to the API rail** (percent, attributed dollars, traffic light). Tooltip adds **Included pool** plus **Total / Auto + Composer / API** ASCII bars; settings enum descriptions updated.
- **Docs:** README / README_CN aligned with behavior (endpoints, thresholds, hover layout).

### 1.1.2

- **Fix:** USD accounts where `planUsage.remaining` is missing (common on Ultra)—derive used cents from `limit` and `totalPercentUsed` (and honor optional `planUsage.used` when present) so the status bar never shows `$0.00` with a non-zero total percent.

### 1.1.1

- USD tooltip shows API vs Auto breakdown percentages from Cursor.

### 1.1.0

- Dual-track support: handles both the legacy "request count" model and the new "USD credit" model, with automatic account detection
- Four status bar templates (percent / amount / amount_with_reset / amount_with_plan)
- Configurable thresholds (warningThreshold / cautionThreshold) and an opt-in over-limit toast
- Three endpoints called in parallel + automatic 401 retry + `…` suffix for partial data
- Code split into `auth.ts` / `cursorApi.ts` / `render.ts` / `extension.ts` / `types.ts`
- **No behavior change for existing users**: the "legacy-first" strategy preserves the v1.0.x experience

### 1.0.3

- retry transient TLS/network failures when requesting the Cursor usage API
- add request timeout handling to avoid hanging refresh attempts
- add regression tests for retryable network errors

### 1.0.2

- fixed failures when `state.vscdb >= 2 GiB`
- added Python `sqlite3` fallback for oversized SQLite files
- improved logging and failure handling

### 1.0.1

- initial release

## License

[MIT](LICENSE)
