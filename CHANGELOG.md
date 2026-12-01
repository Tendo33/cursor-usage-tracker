# Changelog

## 1.1.5 — 2026-11-30

### 修复

- 刷新进行中保留上一次用量；点击状态栏即可刷新；释放时卸下配置监听
- 刷新间隔最短 30 秒，并归一化阈值
- 用量刷新单飞，失败时露出错误

### 依赖

- 升级 uuid、@azure/identity、esbuild、@vscode/vsce、minimatch、tmp、brace-expansion、undici

### 文档

- README 截图收拢到 `docs/screenshots`

## 1.1.4 — 2026-05-08

### 变更

- **悬停卡片**：移除底部 `Billing model` 行；周期改为 **`Renews:`** 仅展示**周期结束日**（去掉起止区间与「还剩几天」）
- **USD 用量块**：Markdown 等宽 fenced `text` 代码块内展示 Included pool 与 Total / Auto / API；条形默认 **24 格**；标题列左填充对齐
- **Legacy 悬停**：进度条与 USD 一致使用加长条形；周期同 **Renews** 单行

### 文档

- README / README_CN：与上述悬停行为一致

## 1.1.3 — 2026-05-07

### 变更

- **USD 状态栏**：当接口返回 `planUsage.apiPercentUsed` 时，交通灯与 `percent` / `amount*` 模板默认以 **API 分路** 为准（金额为 `limit × API%` 折算到同一 included 额度分母上；无该字段时仍用 **total**）
- **USD 悬停卡片**：**Included pool**（total 金额与 total%）+ **Total / Auto + Composer / API** 三组 ASCII 条形图；缺失分路占比时对应条图为 `—`
- 设置项 `statusBarFormat` 的 enum 说明与行为对齐

### 文档

- 更新 `README.md` / `README_CN.md`：三接口说明、API 优先与阈值含义、悬停结构、测试数量

## 1.1.2 — 2026-05-07

### 修复

- **USD credit**：当 `GetCurrentPeriodUsage` 不再返回 `planUsage.remaining`（常见于 Ultra）时，用 `limit` 与 `totalPercentUsed` 反推已用金额，避免出现 `$0.00 / $400` 与百分比不一致
- 支持可选字段 `planUsage.used`（分），若服务端提供则优先采用

## 1.1.1 — 2026-04-29

### 修复

- USD credit tooltip 新增分路占比展示：`API xx% · Auto xx%`
- 保留并透传 Cursor `planUsage.autoPercentUsed` / `planUsage.apiPercentUsed`
- 补充测试，确保 total / api / auto 占比字段被正确写入 snapshot

## 1.1.0 — 2026-04-24

### 新增

- **双轨制**：同时支持「请求次数」与「USD credit」两种 Cursor 计费模型
- **自动账号识别**：插件按「老优先」策略自动判断账号类型
  - 老接口 `maxRequestUsage > 0` → 显示次数（保留 v1.0.x 体验）
  - 否则 → 显示 USD（适配 Pro / Pro+ / Ultra / Free / Team）
- **4 档显示模板**：`percent` / `amount` / `amount_with_reset` / `amount_with_plan`
- **可配置阈值**：`warningThreshold` (默认 70) / `cautionThreshold` (默认 40)
- **超额 toast**：可选 `showOverLimitToast`，默认关
- **三接口并行**：legacy + GetCurrentPeriodUsage + stripe，任一失败仍能展示部分数据
- **细化错误状态**：401 自动清 token 重试 / 网络故障专门提示 / partial 数据用 `…` 后缀

### 变更

- 代码拆分为 `auth.ts` / `cursorApi.ts` / `render.ts` / `extension.ts` / `types.ts`
- 测试迁移到 `tests/` 目录，新增 fixture 表驱动用例（4 USD + 2 legacy）
- v1.0.x 调用 `/api/usage` 的逻辑搬到 `cursorApi.ts::fetchLegacyUsage`，作为双轨制中的 legacy 数据源继续保留

### 兼容性

- **老用户体验完全无变化**。「老优先」策略保证 `maxRequestUsage > 0` 的账号显示与 v1.0.x 完全一致
- 旧 settings 全保留，新 settings 走默认值，无需用户操作

### 已知限制

- Free 账号 fixture 来自社区文档，第一次跑 Free 账号可能需要微调
- Enterprise 账号需要 Admin API Key，本版本不支持

## 1.0.3

详见 README 「更新记录」段。
