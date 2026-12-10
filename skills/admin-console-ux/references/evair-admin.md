# EvairSIM Admin overlay

Read with [SKILL.md](../SKILL.md) when polishing **this** repo (`admin`, Vue 3 + Element Plus).

## Stack (do not fight it)

| Layer | Convention |
|-------|------------|
| Tables | `ProTable` (`src/components/ProTable`) — see `docs/claude/CLAUDE.components.md` |
| i18n | All visible copy via `$t()` / `t()` — `src/languages/modules/zh.ts` + `en.ts` |
| Menus | Runtime: Laravel `GET /v1/admin/menu`; Git source: `src/assets/json/authMenuList.json` — **never** splice menus in `login.ts` for new items |
| Brand primary | `#FF6600` (`src/config/index.ts` `DEFAULT_PRIMARY` + `theme-custom.scss`) |
| Sidebar IA | `.cursor/rules/sidebar-ia.mdc` |
| Traffic display | SI `1 GB = 1000 MB` — `src/utils/trafficDisplay.ts` |

## Browser walkthrough scope (priority order)

1. **卡务管理** — SIM 列表、eSIM 相关
2. **销售运营** — 订单、报表
3. **客户管理** — B2C / B2B（B2B role: only `B2B_ALLOWED_PATHS` menus)
4. **产品中心** — SKU、套餐（skip stub “页面建设中” unless fixing banner)
5. **系统设置** — 用户、菜单、日志

Dev: `pnpm dev` with `VITE_USE_REAL_API` per `.env.development.local`.

## Full walkthrough (46 ops pages)

- Checklist + results: [walkthrough-full-ops-2026-09-17.md](./walkthrough-full-ops-2026-09-17.md)
- Before run: `localStorage.clear()` + hard reload; login clears `geeker-tabs` (see `LoginForm.vue`).
- Do **not** batch `router.push` all routes in one tab session without closing tabs — causes false PASS on title with wrong main content.
- **Browser tool order** (see `.cursor/rules/prefer-cursor-browser.mdc`):
  1. `cursor-ide-browser` — default for walkthrough
  2. `.cursor/mcp.json` → `playwright` MCP — only if user asks or built-in browser blocked
  3. `node scripts/admin-walkthrough.mjs` — last resort (needs `npm i playwright`)

## Vue mapping for skill HTML examples

- Operation column: wrapped globally by `TableColumn` in `.admin-action-btns` (flex, align center, gap).
- Prefer `el-button` `link` or `size="small"` in one row; no `<form>` inside the visible flex row.
- Destructive: `ElMessageBox.confirm` or dialog with **operator-written reason** (see SIM force-off auto-renew).
- Dense lookup lists: [list-density.md](list-density.md). Pass `:search-show="false"`. Title and 「共 N 条」 already share `.header-button-lf` with the 40px `.table-tool-btn` icons. Do not add a second title row.

## Out of scope for this skill pass

- Laravel API / menu DB sync (separate repo + `menus:sync-from-json`)
- Rewriting mega-pages (e.g. cost SKU fixed cost) — only list chrome + alignment unless explicitly scoped
