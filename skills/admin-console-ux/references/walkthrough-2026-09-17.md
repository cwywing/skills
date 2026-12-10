# Browser walkthrough — 2026-09-17

Environment: `pnpm dev` @ `http://127.0.0.1:8848`, branch `feat/admin-console-ux-polish`.

| 页面 | 结果 | 问题 |
|------|------|------|
| 登录 `#/login` | FAIL | 标题仍显示 **Geeker-Admin**（已修：用 `VITE_GLOB_APP_TITLE`）。真实 API 模式：`POST /api/v1/admin/login` 经 Vite 代理到 `evair.zhhwxt.cn` 返回 **405**，无法在本机验真实登录 |
| 首页 `#/home/index` | OK | Mock 登录后欢迎卡正常；侧栏分组可展开 |
| SIM 卡列表 `#/resources/sim/list` | OK（部分） | **标题+共 N 条** 生效；操作列 `topDiff=0`；工具栏 **7+ 按钮** 过密；路由切换后需等 transition 才渲染表格 |
| 电商 eSIM 订单 `#/sales/marketplace-orders` | OK | 筛选+搜索/重置齐全；页内 `h2` 标题，未统一 ProTable `title`+`totalRows` |
| 个人客户 B2C `#/customers/b2c` | OK（部分） | 列表/筛选正常；页标题 **「C端用户管理」** 与菜单「个人客户 (B2C)」不一致 |
| 管理员管理 `#/system/user` | **FAIL** | URL/Tab/面包屑为管理员管理，主区仍渲染 **B2C 用户表**（keep-alive / 多 Tab 切换问题，需单独修） |
| 错误路径探测 | FAIL | `#/customers/b2c/list`、`#/system/adminUser` 等 → 404（勿凭猜测拼 path） |

Mock 走查：本地新增 `.env.development.local` 设 `VITE_USE_REAL_API=false`（gitignore，不提交）。生产走查需可用后端或修正代理。
