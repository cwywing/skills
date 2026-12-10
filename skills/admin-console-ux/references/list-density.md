# Dense ops lists（运营列表密度）

Read when an operator says the list shows too few rows, the fields do not match how they work, or a screenshot of a tall multi-line table. This is the method used on 电商 eSIM 订单, 个人客户 (B2C), and 充值管理 (2026-12-10).

Goal: the first screen is the table. On a normal desktop, about **7–9 data rows** should be visible before scrolling. Do not chase 12+ rows by deleting status meaning or tag color.

## Order of work

1. See what eats height: stat cards, an open search form, three-line cells, a wide action column.
2. Collapse search on this page. Leave the existing filters in place.
3. Flatten stats into one strip. Keep a click only when that number already filters the table.
4. Merge columns that ops read as one fact. Keep colored tags.
5. Leave 查看 on the row. Put secondary and dangerous actions in 更多.
6. Name the time column with the clock the cells actually use.
7. Check in the browser: more rows, tags still colored, search icon opens and closes the filters, a dangerous action still asks before it runs.

## Search

`ProTable` shows the search form by default (`searchShow: true`). A dense lookup list passes `:search-show="false"`. The header search icon still toggles those same filters.

- Do not add a second filter bar.
- Do not invent one keyword box, a date range, or a status value the list API does not accept.
- Do not put two different facts in one dropdown. Order status and “message sent” are not the same filter.
- Do not collapse search on every admin page. Short settings tables can stay open. Use this when the open form squeezes the grid.

## Stats

One horizontal strip: short label, then the number. Refresh is a normal primary button, not a full-height color block.

A number that does not filter the list is not a button. A number that already drills into the table stays a clickable chip (充值管理: 今日金额, 失败待退款, 退款处理中). Do not add a control the page does not have, such as “同步最新订单”.

## Columns

Fewer columns. Two lines when that is enough; three lines when the operator asked for stacked status or time. A primary line plus a muted sub-line beats another sparse column.

- **Identity.** One column. An icon tells SKU, email, username, and phone apart. The platform icon sits with the platform name, in the same column as the order id. Keep copy on the id.
- **Status.** Merge 领取, 交付, and 卡状态 into one column, still as tags. Copy can read 已领取（1/1）, 站内信未打开, 使用中（剩余 N%）. Color stays success / warning / info / danger. Do not replace those tags with plain text.
- **Catalog vs this row.** 「已下架」means the shop plan is off the shelf. It does not mean this order failed. Put it in the detail drawer, not a danger tag on every old row.
- **Search that has no column.** Set `isShow: false` and keep `search`. The filter stays; the grid does not.
- **Money.** Amount, cost, and profit can share one cell. Keep the profit color.
- **Counts that navigate.** SIM count and order count stay links.

## Actions

查看 stays visible. 更多 holds the rest: impersonate, enable/disable, refund, void, retry. Do not show an action the row cannot use (an Amazon marketplace order does not get 退回红茶成本). Confirm and reason dialogs stay on destructive actions.

## Time

The column header names the clock. Missing times show 「—」. Hover can keep the full timestamp.

| API shape | How to render | Header |
|-----------|----------------|--------|
| `toDateTimeString()` in app timezone UTC, shown as that string | Shorten the string. Do not pass it through `formatDateTime` — dayjs will treat a clock with no offset as local time. | `时间（UTC）` |
| ISO 8601 with an offset, already shown via `formatDateTime` | Keep `formatDateTime`. Header uses `getBrowserTimezone()`. | `时间（{zone}）`, for example Asia/Shanghai |

Stack the times the operator actually uses: 创建 / 安装 / 激活, 注册 / 最近, or 支付 / 创建 / 激活.

## ProTable chrome

Title and 「共 N 条」sit in `.header-button-lf`, on the same row as `.header-button-ri`. Do not add another `.pro-table-page-header` row above the tools. The circle tool buttons are 40×40 (`.table-tool-btn`).

Drawer tables that are deliberately not ProTable stay that way.

## Worked pages

| Page | Route | Applied |
|------|--------|---------|
| 电商 eSIM 订单 | `/#/sales/marketplace-orders` | Search collapsed; stat strip; platform + order in one column; fulfillment tags; time UTC; 更多 |
| 个人客户 (B2C) | `/#/customers/b2c` | Search collapsed; stat strip; customer identity; source + channel tags; SIM / orders; time UTC; 更多 |
| 充值管理 | `/#/finance/recharge-records` | Search collapsed; clickable stat chips; order + plan + email; status tags; money stack; time in the browser zone |
