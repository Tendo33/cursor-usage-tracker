<div align="center">

<img src="docs/assets/hero.webp" alt="Cursor Usage Tracker" width="100%" />

<br />

<h3>在状态栏实时掌握 Cursor 剩余配额——自动识别 USD Credit 与旧版请求次数双轨计费，提供等宽悬停明细与 2 GiB+ SQLite 降级读取。</h3>

<p>
  <a href="CHANGELOG.md"><img src="https://img.shields.io/badge/Version-1.1.5-14B8A6?style=flat&labelColor=0D1117" alt="Version 1.1.5" /></a>
  <a href="package.json"><img src="https://img.shields.io/badge/Cursor_%7C_VS_Code-1.85%2B-1F2937?style=flat&labelColor=0D1117&logo=visualstudiocode&logoColor=E5E7EB" alt="Cursor | VS Code 1.85+" /></a>
  <a href="src"><img src="https://img.shields.io/badge/TypeScript-5.3-1F2937?style=flat&labelColor=0D1117&logo=typescript&logoColor=E5E7EB" alt="TypeScript" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-1F2937?style=flat&labelColor=0D1117" alt="License MIT" /></a>
</p>

<p>
  <a href="#快速开始">快速开始</a> &nbsp;·&nbsp;
  <a href="#核心亮点">核心亮点</a> &nbsp;·&nbsp;
  <a href="#工作原理">工作原理</a> &nbsp;·&nbsp;
  <a href="#参考文档">参考文档</a>
</p>

<sub><a href="README.md">English</a> &nbsp;/&nbsp; <strong>简体中文</strong></sub>

<br />

<img src="docs/assets/showcase.webp" alt="Cursor Usage Tracker 状态栏展示" width="100%" />

</div>

> [!IMPORTANT]
> 本项目为**非官方**扩展。所有逻辑均在本地执行，不经过任何第三方中转服务器：扩展读取本机 Cursor 会话信息后，直接请求 Cursor 官方接口（`GET /api/usage`、`POST .../GetCurrentPeriodUsage` 与 `GET /api/auth/stripe`）。

## 核心亮点

- **双轨计费自动识别** — 按「老优先」策略自动判断账号模型：兼容旧版请求次数（500 / 2000 次/月）与新版 USD Credit（Free、Pro、Pro+、Ultra、Team）。当接口返回 `apiPercentUsed` 时，状态栏默认以 API 分路为准。
- **状态栏模板与悬停明细卡片** — 提供 4 档显示模板（`percent`、`amount`、`amount_with_reset`、`amount_with_plan`）及可配置绿/黄/红阈值；悬停显示等宽 24 格 ASCII 条形图（`Total` / `Auto + Composer` / `API`）与 `Renews` 周期结束日。
- **单飞刷新与瞬态容错** — 用量刷新采用单飞控制，刷新中保留上一次有效读数并限制最短 30 秒间隔；三接口并行请求，自动重试瞬态网络异常与 401 令牌缓存，部分接口失败时保留可用数据并附 `…` 后缀。
- **2 GiB+ 大库自动降级** — 常规情况在内存中通过 `sql.js` 读取 `state.vscdb` 中的 `cursorAuth/accessToken`；当数据库达到或超过 2 GiB 触发 Node.js `ERR_FS_FILE_TOO_LARGE` 时，自动切换本地 Python `sqlite3` 回退读取。

### 支持的账号类型

| 计费模型 | 计划类型 | 状态栏 `amount` 典型示例 | 说明 |
| --- | --- | --- | --- |
| 请求次数（老账号） | Legacy Pro / Business | `🟢 0/500` · `🟡 1200/2000` | 老接口返回 `maxRequestUsage > 0` 时自动优先采用 |
| USD Credit | Free | `🔵 Free` | 无固定美元额度上限 |
| USD Credit | Pro / Pro+ / Team | `🟢 $0.00/$20` · `🟢 $0.00/$70` | 无 API 分路字段时按 total 已用金额展示 |
| USD Credit | Ultra（`$400` included） | `🔴 $344.00/$400`（API 86%）或 `🟢 $42.30/$400` | 接口返回 `apiPercentUsed` 时优先以 API 分路渲染 |

> [!NOTE]
> 当接口返回 `apiPercentUsed` 时，状态栏上的 API 金额按 `included_limit × (apiPercentUsed / 100)` 线性折算到同一 Included 额度分母上，且黄/红灯阈值（`cautionThreshold` / `warningThreshold`）也作用于该百分比。需要 Admin API Key 的 Enterprise 账号暂不支持。

## 快速开始

### 打包并通过 VSIX 安装

```bash
git clone https://github.com/Tendo33/cursor-usage-tracker.git
cd cursor-usage-tracker
npm install
npm run compile
npm run package
```

构建完成后会在项目根目录生成 `cursor-usage-tracker-1.1.5.vsix`，随后在 Cursor 或 VS Code 中安装：

1. 打开命令面板（macOS 按 `Cmd+Shift+P`，Windows / Linux 按 `Ctrl+Shift+P`）。
2. 执行 `Extensions: Install from VSIX...` 并选中生成的 `.vsix` 文件。
3. 如提示重载窗口，按提示重启编辑器即可。

### 开发模式运行

```bash
npm install
npm run compile
```

在 Cursor 或 VS Code 中按 `F5` 启动 Extension Development Host。日常使用时直接点击状态栏项即可手动刷新配额（`cursor-usage-tracker.refresh`），排查路径或接口响应可在命令面板运行 `查看 Cursor Usage Tracker 日志`（`cursor-usage-tracker.showLogs`）。

## 工作原理

扩展在 `onStartupFinished` 激活后，从本地读取 `user_*` 标识与 `state.vscdb` 中的 `cursorAuth/accessToken`（大库自动降级至 Python `sqlite3`），随后并行请求三个 Cursor 接口并合并为统一的 `AccountSnapshot` 快照。

```mermaid
%%{init: {'theme': 'base', 'themeVariables': {'primaryColor': '#111827', 'primaryTextColor': '#F9FAFB', 'primaryBorderColor': '#374151', 'lineColor': '#6B7280', 'secondaryColor': '#1F2937', 'tertiaryColor': '#0D1117', 'fontFamily': 'ui-sans-serif, system-ui, sans-serif'}}}%%
flowchart LR
    A["本地用户 ID<br/>sentry/*.json 或 storage.json"] --> B["Access Token<br/>state.vscdb (sql.js / Python 2GiB+)"]
    B --> C["并行请求 Cursor 接口<br/>legacy · period usage · stripe"]
    C --> D["AccountSnapshot<br/>老优先 + API 分路合并"]
    D --> E["状态栏与悬停卡片<br/>4 档模板 + 24 格条形图"]

    classDef surface fill:#111827,stroke:#374151,color:#F9FAFB,stroke-width:1.2px
    classDef accent fill:#14B8A6,stroke:#14B8A6,color:#0D1117,stroke-width:1.4px
    class A,B,C,E surface
    class D accent
```

## 参考文档

### 配置项

| 配置项 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `cursorUsageTracker.refreshInterval` | `number` | `300` | 自动刷新间隔（秒），最短 `30` 秒并自动归一化 |
| `cursorUsageTracker.showInStatusBar` | `boolean` | `true` | 是否在状态栏显示配额指示器 |
| `cursorUsageTracker.statusBarFormat` | `string` | `amount` | 状态栏模板：`percent` \| `amount` \| `amount_with_reset` \| `amount_with_plan` |
| `cursorUsageTracker.cautionThreshold` | `number` | `40` | 黄灯阈值（`0`–`100`，自动约束 `<= warningThreshold`） |
| `cursorUsageTracker.warningThreshold` | `number` | `70` | 红灯阈值（`0`–`100`） |
| `cursorUsageTracker.showOverLimitToast` | `boolean` | `false` | 超额时弹出系统通知（默认关闭） |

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
<summary><strong>状态栏模板、运行状态与悬停卡片明细（Display &amp; States）</strong></summary>

### 4 档显示模板

- `percent` — 仅百分比（`🟢 11%` 或 `🔴 86%`；USD 含 API 分路时优先显示 API%，否则 total%）
- `amount`（默认）— 金额或次数（`🟢 $42.30/$400`、`🔴 $344.00/$400` 或老账号 `🟢 0/500`）
- `amount_with_reset` — 同 `amount` 加重置倒计时（`🟢 $42.30/$400 ·7d`）
- `amount_with_plan` — 同 `amount` 加计划名（`🟢 Ultra $42.30/$400`）

### 通用状态指示

- `$(sync~spin) Loading...` — 首次加载中（后续刷新期间保持显示上一次有效读数）
- `$(warning) No ID` — 未在本地找到合法的 `user_*` 标识
- `$(warning) Re-login` — 会话已过期（清除缓存 token 重试后仍返回 401）
- `$(warning) Network` — 全部上游接口请求失败
- 末尾带 ` …` — 部分接口失败，但仍保留已获取数据展示

### 悬停卡片内容

- 计划名称与订阅状态（`active` / `trialing` / `cancelled` / `past_due`）
- **USD Credit**：等宽 `text` 代码块展示 **Included pool**（`$已用 / $上限`、total%），以及标题左对齐的 **Total / Auto + Composer / API** 三组 24 格 ASCII 条形图（缺失分路显示 `—`），底部 **Renews** 仅展示周期结束日期
- **旧版请求次数**：已用 / 上限 / 百分比 + 24 格进度条与 **Renews** 周期结束日
- 预付余额（Stripe `customerBalance` 为负时展示）与警告列表（`over_limit`、`payment_failed`、`pending_cancellation`、`trialing`）

</details>

<details>
<summary><strong>本地存储路径、常见问题排查与开发指南</strong></summary>

### 用户 ID 查找路径（优先 `sentry`，再退回旧路径）

- **Windows**：`%APPDATA%\Cursor\sentry\scope_v3.json`、`%APPDATA%\Cursor\sentry\session.json`，旧路径 `%APPDATA%\Cursor\User\globalStorage\storage.json`
- **macOS**：`~/Library/Application Support/Cursor/sentry/*.json`
- **Linux**：`~/.config/Cursor/sentry/*.json`

### Access Token 查找路径（`state.vscdb`）与 2 GiB+ 回退顺序

- **Windows**：`%APPDATA%\Cursor\User\globalStorage\state.vscdb`（Python 回退：`python` → `py` → `python3`）
- **macOS**：`~/Library/Application Support/Cursor/User/globalStorage/state.vscdb`（Python 回退：`python3` → `python`）
- **Linux**：`~/.config/Cursor/User/globalStorage/state.vscdb`（Python 回退：`python3` → `python`）

当 `state.vscdb` 超过 Node.js 2 GiB 的 `readFileSync` 上限时，扩展自动调用本机 Python 内置 `sqlite3`。

### 常见问题排查

- **显示 `No ID`**：本机 Cursor 尚未完成登录、使用了非默认数据目录，或本地 `sentry` / `storage.json` 中缺少 `user_*` 记录。请在命令面板运行 `查看 Cursor Usage Tracker 日志` 检查实际检索路径。
- **显示 `Re-login` 或 `Network`**：本地会话已过期（请重新登录 Cursor 后点击状态栏刷新）、无法读取 `state.vscdb`，或上游接口返回错误。
- **2 GiB+ 大库降级未生效**：确认系统 `PATH` 中存在 `python3`（macOS / Linux）或 `python` / `py`（Windows），安装后点击状态栏重试。

### 项目结构与开发命令

```text
cursor-usage-tracker/
├── src/
│   ├── extension.ts        # VS Code 入口、状态栏与单飞刷新调度
│   ├── auth.ts             # userId / accessToken / cookie 提取与 2 GiB+ 回退
│   ├── cursorApi.ts        # 三接口并行客户端 + 瞬态重试 + mergeIntoSnapshot
│   ├── render.ts           # 纯函数渲染器（双模型 × 4 模板 + 悬停卡片）
│   └── types.ts            # AccountSnapshot 与接口类型定义
├── tests/                  # 42 个单元与 fixture 回归测试
├── assets/                 # 扩展图标（package.json 引用）
└── docs/
    ├── assets/             # 启动视觉主图与展示图
    └── screenshots/        # 状态栏实机截图
```

```bash
npm install
npm run compile         # 使用 esbuild 构建扩展产物
npm run watch           # 监听源码变更自动重建
npm test                # 编译测试（tsc）并运行 42 个 Node.js 单元测试
npm run package         # 使用 vsce 打包 .vsix
```

完整版本变更记录见 [CHANGELOG.md](CHANGELOG.md)。

</details>

---

<div align="center">
  <sub>Licensed under <a href="LICENSE">MIT</a> &nbsp;·&nbsp; Built by <a href="https://github.com/Tendo33">Simon Sun (@Tendo33)</a></sub>
</div>
