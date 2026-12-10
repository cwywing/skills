# 全量运营侧栏走查 — 2026-09-17

**范围**：`authMenuList.json` 中 **未隐藏**、非 `/demo/*` 的 **46** 个叶子路由（与生产侧栏一致）。  
**环境**：`pnpm dev` → `http://127.0.0.1:8848`（端口占用时会递增），`VITE_USE_REAL_API=false`（`.env.development.local`，未提交）。  
**工具**：**Cursor 自带浏览器** `cursor-ide-browser`（正路，见 `.cursor/rules/prefer-cursor-browser.mdc`）；辅以 `browser_cdp` / 截图。Playwright MCP（`.cursor/mcp.json`）与 `scripts/admin-walkthrough.mjs` 仅为备选。

### 2026-09-17 复验（Cursor 浏览器，Mock）

- 登录：`admin@example.com` / 任意密码；走查前 `localStorage` 清 `geeker-tabs` 并硬刷新。
- **单 Tab / `browser_navigate` 直达**：46 条路由中 **45/46** 主区内容与 document title 一致（首页 transition 内 `.el-main` 可能暂时 0 字，属 WARN）。
- **禁止**：未清 Tab 时并行 CDP / 连续 `location.hash` 扫全站（会堆 Tab 或 transition 误判 SHORT）；两路 CDP 并行会串结果。
- **仍 FAIL（多 Tab）**：
  1. `B2C` ↔ `管理员管理`：先开两 Tab 再点回 `个人客户 (B2C)` → URL/Tab 为 B2C，主区仍为管理员筛选（用户名/姓名）。
  2. 「关闭所有」后 Tab 仅「首页」、URL `#/home/index`，主区仍残留上一页（如统一通知中心）— 需刷新或再修 Main/keep-alive。
- **单页复验**：`#/products/red-tea/packages` → 主区「供应商套餐资源库」OK；`#/resources/sim/list` →「SIM列表 共 N 条」OK。

## 走查方法（skill 强制）

1. 登录前：`localStorage.clear()` + 硬刷新（否则 `geeker-tabs` 多 Tab 会导致 **主区串台**）。
2. Mock 登录：`admin@example.com` / 任意密码。
3. **逐页**打开：`location.href = base + '#'+path` 或侧栏点击；每页等待 transition 结束（约 1–2s）再判主区。
4. 禁止在未清 Tab 时连续 `router.push` 46 次（会误判，已实测）。

## 已修复（本分支）

| 项 | 提交意图 |
|----|----------|
| `keepAlive` 使用 `route.name` 与 `tabs` 一致 | `tabs.ts` / `MoreButton.vue` |
| 去掉 `Main` 的 `wrapperMap` 包装 | `layouts/components/Main/index.vue` |
| 登录成功清除 `geeker-tabs` persist | `LoginForm.vue` |

## Browser walkthrough（46 页）

| 页面 | 结果 | 问题 |
|------|------|------|
| 首页 `/home/index` | OK | 欢迎卡；首屏 transition 内主区可能暂时为 0 字 |
| 数据看板 `/sales/dashboard` | OK | Mock 仪表盘 |
| 优惠券模板 `/sales/coupons` | OK | 列表+筛选 |
| 电商 eSIM 订单 `/sales/marketplace-orders` | OK | 搜索/重置齐全 |
| 平台 SKU 映射 `/sales/marketplace-skus` | OK | |
| 业务数据分析 `/sales/analytics` | OK | 图表区 Mock |
| 业务分部热点图 `/sales/heatmap` | OK | |
| 个人客户 B2C `/customers/b2c` | OK* | 单页 OK；页内 h2「C端用户管理」与菜单不一致；*多 Tab 切回会串台（见上） |
| 客户列表 B2B `/customers/b2b/tenants` | OK | |
| 钱包管理 `/customers/b2b/wallet` | OK | |
| 基础报价 `/customers/b2b/base-quote` | WARN | 偶发 overlay/短主区，需单页重验 |
| 流量使用 `/customers/b2b/traffic-usage` | OK | |
| 销售额报表 `/customers/b2b/sales-revenue` | OK | |
| 产品管理 `/products/sku` | OK | |
| 供应商管理 `/products/suppliers` | OK | |
| PCCW 套餐 `/products/pccw/packages` | OK | 页头常为「套餐管理系统」 |
| PCCW 充值套餐 `/products/pccw/recharge-packages` | OK | 同组件多路由 |
| PCCW 流量策略 `/products/pccw/traffic-policy` | OK | |
| RED TEA 总览 `/products/red-tea/overview` | OK | |
| RED TEA 套餐 `/products/red-tea/packages` | OK | 已修 `common.export`、按钮 hover、`SearchForm` 合并尺寸（全站） |
| RED TEA 充值 `/products/red-tea/recharge-packages` | OK | |
| SIM 卡列表 `/resources/sim/list` | OK | ProTable「SIM列表 + 共 N 条」；工具栏过密 |
| SIM 快速诊断 `/resources/sim/inspect` | OK | |
| SIM 卡统计 `/resources/sim/statistics` | OK | |
| 发货管理 `/resources/sim/channel-sku` | OK | |
| 流量池 `/resources/sim/traffic-pools` | OK | |
| CDRs `/resources/sim/cdrs` | OK | |
| QR 扫码分析 `/resources/esim/qr-analytics` | OK | |
| 渠道分析 `/resources/esim/channels` | OK | |
| PCCW 流量使用分析 `/finance/carrier-usage` | OK | |
| SKU 固定成本 `/finance/sku-fixed-cost` | OK | 页体复杂，建议单独 UX 迭代 |
| PCCW 流量成本 `/finance/traffic-cost/pccw` | OK | |
| RED TEA 流量成本 `/finance/traffic-cost/red-tea` | OK | 已修 ProTable 标题 key 路径 |
| 充值管理 `/finance/recharge-records` | OK | |
| 利润报表 `/finance/profit-report` | OK | |
| 通知管理 `/support/notifications` | OK | |
| 客服聊天 `/support/chat` | OK | `isKeepAlive: false` |
| 客户资料 `/support/customer-profiles` | OK | |
| 租户管理 `/system/tenant` | OK | |
| 系统配置 `/system/platform` | OK | |
| 管理员管理 `/system/user` | FAIL* | 直达 OK（管理员筛选+新增）；与 B2C 双 Tab 切回 B2C 主区仍显示管理员表单 |
| 角色管理 `/system/role` | OK | |
| 菜单管理 `/system/menu` | OK | |
| 系统日志 `/system/logs` | OK | |
| 前端错误日志 `/system/errorLogs` | OK | |
| 统一通知中心 `/system/notificationCenter` | OK | 筛选含英文枚举 pending/sent（应用中文 Tag） |

## 未纳入本次 46（说明）

| 类型 | 说明 |
|------|------|
| `isHide: true` | 创建页、`/sales/orders`、`/sales/activation-funnel`、`products/red-tea/sku-stub` 等 |
| `/demo/*` | 示例中心整组（侧栏隐藏），约 40+ 页 — 需要时单独开一轮 |
| 带 `:id` 动态路由 | 需 Mock id，未自动化 |

## 复跑（推荐）

在 Cursor 中：`pnpm dev` → `browser_navigate` 登录页 → 清 `localStorage` → Mock 登录 → **逐页** `browser_navigate` 到 `#/path` + `browser_snapshot` / 截图，更新本表。

备选（仅内置浏览器不可用或你明确要求时）：

- MCP：启用 `.cursor/mcp.json` 的 `playwright` 服务（与 StarCore 相同配置）
- 脚本：`node scripts/admin-walkthrough.mjs --base=http://127.0.0.1:8848`（需本机安装 Playwright）

## Not done / risks

- 真实 API：`evair.zhhwxt.cn` 代理登录 **405**，生产走查需本地 Laravel 或修正代理。
- **多 Tab keep-alive**：`关闭所有` 后主区不跟当前 Tab；B2C ↔ 管理员切换仍串台 — `Main/index.vue` 的 `keep-alive` + `tabs` 联动需继续修（勿只靠清 `geeker-tabs`）。
- 组件 `name`（如 `Sim`）与路由 `name`（`simList`）不一致时，`keep-alive` 缓存失效 — 后续可对齐 `defineOptions`。
- 通知中心筛选 **pending/sent** 等英文选项 — ops 习惯应中文 Tag。
- 业务数据分析页部分 KPI 文案仍为英文（MoM 等）— P2 文案统一。
