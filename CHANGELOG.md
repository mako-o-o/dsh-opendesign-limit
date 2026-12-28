# Changelog

## 1.0.8

### Changed — 额度胶囊移到搜索下拉框与模型选择器之间

- 紧凑胶囊在 `conversation.input.right` 列表里的 `order` 从 `40` 改为 `1000`。
  该列表按 `(priority, order)` 升序渲染，并且整体位于宿主
  `conversation.input.model` 之前；`dsh-free-search` 的搜索下拉框是 `order: 100`，
  所以新顺序是：搜索下拉框 → 额度胶囊 → 模型选择器。
- 位置不是随机的，完全由各插件源码里的注册 `order` 决定（同 `order` 时才是
  注册顺序，也就是插件加载顺序）。

## 1.0.7

### Fixed — 支持 DSH 0.4.x

- `engines.dsh` 从 `>=0.2.2-rc.1 <0.3.0-0 || ^0.3.0-rc.1` 放宽为
  `>=0.2.2-rc.1 <0.5.0-0`，覆盖 0.4.0-rc.1 及整个 0.4.x；`@deepseek-ai/dsh-tools`
  的 peer 范围同步放宽。
- DSH 0.4.0-alpha.2 起 Timer 服务键从 `timer` 迁到 `std:timer`。插件现在同时注册
  `std:timer` 与 `timer` 两种注入（单次启动保护），0.2.2–0.3.x 与 0.4.x 都能正常
  启动每 30 秒的自愈刷新。
- 核对 0.4 升级项：本插件使用的 `defineTool` / `ctx.tools.register`、
  `connection.fetch.register`、`credentials` 记录 API、`configEditor.configuration()`、
  客户端 `configForms` / `modelDirectories`、四个槽位与 `__ModuleLoader__` 协议均仍在；
  除 Timer 服务键外没有其它命中项。

## 1.0.6

### Added — 紧凑面板的额度金额单位开关与顶部套餐信息

- 新增配置项 `showCredits`（默认 `false`，仅在布局 A 显示）：开启后，5 小时 / 7 天额度下方的金额直接显示接口的 credits，例如 `剩 48,600 / 50,000 credits`；关闭时仍按 `creditsPerUsd` 折算成美元。
- 设置页会在保存时只写入当前布局可见的开关；切到布局 B 时该开关隐藏且不会被保存。
- 钱包余额仍来自 `balanceUsd`，始终以美元显示，不受该开关影响。
- 紧凑面板顶部新增套餐与订阅到期时间（`codingPlan.tier` / `membershipTier`、`subscriptionCurrentPeriodEnd`，按读者本地时区显示），不显示订阅开始时间。
- 浏览器通道的 `coding-plan-usage` 路径也补拉 `billing/summary`，让上面的到期时间与 `creditsPerUsd` 在该通道同样可用；摘要失败不影响额度窗口读取。

## 1.0.5

### Changed — 紧凑面板（layout A）重做视觉，修复暗色主题下发灰

暗色主题下，DSH 的 `--dsw-alias-bg-overlay` 是中性灰 `rgb(97,102,107)`，套在近黑的
对话界面上既突兀又压低对比度。紧凑面板现在带自己的两套配色，不再依赖该令牌：

- **暗色**：`body[data-ds-dark-theme]` 下用近黑表面 `#16171b`、细描边与较弱阴影、白字
  `#f4f4f6` / 灰字 `#8f9199`；**浅色**仍是白卡片，保持原来的亮度关系。
- **进度环取代进度条**：每个窗口右侧用 17px 环形进度（SVG `pathLength=100` +
  `stroke-dasharray`），剩余 97% / 77% 一眼可比；健康、≤25%、≤5% 三档用
  绿 / 琥珀 / 红，胶囊圆点取同一个 tone 令牌。
- **层级重排**：标题与读取时间为低对比小字，窗口名为白字主信息，金额与重置倒计时
  收成一行灰字；钱包余额、本次读数通道归到分隔线下的 facts 区；刷新按钮改为中性描边按钮。
- 顺带更新 `docs/layout-a-panel.png` 与 `docs/layout-a-pill.png`（由真实组件树重新捕获）。

## 1.0.4

### Docs — DSH Desktop 支持说明

DSH Desktop（Electron 壳，页面在 `dsh-app://app/`）同样可以运行本插件：桌面壳把
`/api/opendesign-limit/*` 的请求转发给已认证的 Host，`connection.fetch.register`
注册的路由与载体无关；浏览器通道的登录态存在共享的 `credentials` 记录里，
Web 上登录过的 cookie 在桌面端直接可用。本次只补了 README 的安装说明，没有改代码。

已在 DSH Desktop 0.3.0-rc.4（Windows）上验证：额度胶囊、宿主路由与登录态读取正常。

## 1.0.3

### Fixed — 支持 DSH 0.3.x

DSH 0.3.0-rc.1 拒绝加载本插件，报 `incompatible-version`，因为 `engines.dsh` 的上界停在
`<0.3.0-0`：

```
Plugin dsh-opendesign-limit@1.0.2 is incompatible with dsh 0.3.0-rc.1:
requirements {"engines.dsh":">=0.2.0-rc.1 <0.2.2-0 || >=0.2.2-rc.1 <0.3.0-0"}
```

改成：

```json
"engines.dsh": ">=0.2.2-rc.1 <0.3.0-0 || ^0.3.0-rc.1"
```

同时删掉 `<0.2.2-0` 那一段——那段从来没有实际验证过，只存在于最初的清单里。保留自
0.2.2-rc.1 起的支持，新增 0.3.0-rc.1 到 0.3.x（不跨 0.4）。

### 为什么只是改声明

本插件用到的宿主接口在 0.3.0-rc.1 里都还在，没有任何一条 0.2.x → 0.3.x 的升级项触及它们：

| 用途 | 0.3.0-rc.1 上的状态 |
| --- | --- |
| `defineTool`、`ctx.tools.register` | `@deepseek-ai/dsh-tools` 0.3.0-rc.1 仍有导出与该方法 |
| `ctx.connection.fetch.register` | 宿主自身多个插件仍用同一写法 |
| `credentials` 的 `readRecord` / `modifyRecord` / `deleteRecord` | 签名未变 |
| `configEditor.configuration()` | 仍在 |
| `timer` 服务与 `ctx.interval` | 仍在（`cordis-plugin-timer`） |
| 槽位 `conversation.input.right`、`settings.section`、`settings.section.icon`、`plugins.bundle.config` | 四个都还在 |
| `window.__ModuleLoader__.load` 客户端加载协议 | 未变，`<包名>/client` 仍是推荐写法 |
| 客户端 React | 0.3 起为 React 19；本插件只用 `useState/useEffect/useMemo/useRef/useCallback/useSyncExternalStore/createElement`，无已移除 API |

## 1.0.2

### Fixed — 插件管理页的卡片缺简介

`package.json` 的 `exports` 没有导出 `./package.json`。宿主的 `readPluginMeta()` 会通过
`<包名>/package.json` 读取 `description` 作为卡片简介与详情页标题的兜底，未导出时该读取
失败，卡片就只剩名称、版本号和「添加备注」。

补上 `"./package.json": "./package.json"`。中英文 `locale/*.json` 里的 `meta.description`
本来就有，这一项只是把宿主读取清单的那条路接通。

## 1.0.1

首个正式版本。

> 版本号跳过 1.0.0：首次发布时 `npm stage publish` 在 registry 上留下了一条状态为
> `staged` 的 1.0.0 记录，而 npm 的 stage 写接口（approve / reject / DELETE）对该记录
> 一律返回 404，unpublish 又被 granular token 的 2FA 策略拒绝——那条记录清不掉，
> 于是 `PUT` 1.0.0 一直回 409。1.0.1 是同样代码、同一个 tarball 内容，只是换了个号。

### 读数

- Design Plan 的两档滚动窗口：5 小时（50,000 credits）与 7 天（150,000 credits），百分比由精确的 credits 字符串在 BigInt 里算出，不经过浮点。
- 钱包余额、`creditsPerUsd`（优先取 `billing/summary`，读不到才退回常量）、套餐档位与周期结束时间。
- **外推天数**：照当前消耗速度还能撑几天，速率取自窗口自身的锚点，不依赖进程存活时长；与窗口距重置的天数并列比较，快用完时标黄、不足一天标红。本窗口尚未消耗时明说「还没消耗」，不报「0 天」。

### 两条凭据通道

| 通道 | 凭据 | 从哪来 | 读哪个接口 |
|---|---|---|---|
| `local` | `controlKey` | `vela login` / 桌面端写进 `~/.amr/config.json` | `billing/preflight` |
| `browser` | 会话 cookie | 在临时 Chrome 窗口里真人登录，宿主通过 CDP 收割 | `coding-plan-usage`，不通退 `preflight` |

- `source` 三档：`auto`（本机 key 优先，凭据层面失败才换通道）/ `local` / `browser`。
- 登录流程：宿主机拉起一次性 `--user-data-dir` 的 Chrome → 真人登录 → CDP 收割 cookie → **实测调一次接口，2xx 才写入** → 关窗删临时 profile。cookie 存进 DSH 凭据记录，不进 `cordis.patch.yml`，前端只看到掩码。
- 手动粘贴 Cookie 作为远程场景的退路，同样实测通过才写入，失败不覆盖已有登录态。
- 远程访问（非回环 `Host`）时登录直接判为不可用并说明原因。

### 界面

- 输入框额度条落在 `conversation.input.right`，`order: 40`；只在会话当前模型属于本供应商时出现。
- 两种布局，独立组件树：`compact`（28px 胶囊 + 明细面板）与 `studio`（430px 仪表盘：大数字、走势线、双列窗口网格、元数据行）。类名前缀 `odg-*` / `dsh-balance-*` 相互隔离。
- 设置页（菜单名「OpenDesign」）**只放配置**：凭据来源、登录、粘贴 Cookie、布局、刷新与超时。额度数字只在胶囊与它的展开面板。
- 依赖选中项的字段才出现：登录与粘贴面板只在 `source = browser` 时渲染，B 专属的三个开关只在 `layout = studio` 时渲染。
- 保存只写屏幕上实际存在的字段，恢复默认覆盖全部字段。
- 导航图标用 OpenDesign 官方 mark，按路径几何渲染并跟随 `currentColor`。

### 宿主

- 路由全部在 `/api/opendesign-limit/*` 后面：`snapshot`、`login`、`login/status`、`logout`、`credential`。
- 胶囊读宿主缓存，宿主自行决定这次读能否变成控制面请求（最小间隔 + 失败冷却 + `turn/end` 触发 + 30 秒自愈）；手动刷新绕过冷却。
- 读失败不清空数字：上一次真实读数继续显示并标记为过期。
- `opendesign_limit` 工具返回完整读数，并带上这次是哪个通道、哪个接口答的。
