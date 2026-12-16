# Precious Metals · 贵金属

## 中文

菜单栏贵金属行情：菜单栏显示上海金 Au9999（元/克）和当日涨跌，面板列国际金银铂钯、上海金 Au9999 / Au(T+D)、上海银 Ag(T+D)，以及金银比、内外盘溢价、美元指数和美元/人民币。

**用法**：下载 `precious-metals.bar` 双击安装，或在 Awesome.Metrix.Bar 里安装。无需账号和 Key。点任意一行看详情，上海三行带 10 日走势。刷新间隔可选（手动 / 1 / 5 / 15 分钟，默认 1 分钟），面板顶部切换并记住选择；点右上角刷新按钮可随时手动刷新。

## English

A menu-bar dashboard for precious metals. The menu bar shows Shanghai gold
Au9999 (CNY/g) with its day change; the panel lists international gold
(XAU/USD), Shanghai gold Au9999 and Au(T+D), international silver (XAG/USD),
Shanghai silver Ag(T+D), platinum and palladium, then derived rows: gold/silver
ratio, Shanghai-London premium, US Dollar Index (DXY) and USD/CNY.

## Install

Download `precious-metals.bar` and double-click it, or install it from
[Awesome.Metrix.Bar](https://awesome.metrix.bar/dashboards/precious-metals)
once it is listed there. No key, no login, no setup.

## Data sources (public, no key, no login)

- **International metals** (XAU/XAG/XPT/XPD): Sina Finance real-time quotes
  (`hq.sinajs.cn`, `hf_XAU` / `hf_XAG` / `hf_XPT` / `hf_XPD` — London spot
  gold & silver, NYMEX platinum & palladium). Change is intraday vs the open.
- **Shanghai gold/silver** (Au9999, Au(T+D), Ag(T+D)): daily history tables
  from [jinjia68.com](https://www.jinjia68.com/gold-price/au9999). SGE
  publishes a daily sampled reference price, so these rows show the latest
  trading day's sampled price with its date. Change keeps the SGE-published %
  (vs the previous settlement price).
- **DXY and USD/CNY**: Sina Finance real-time quotes (`DINIW` / `USDCNY`).

Select a row to inspect its details below the table. Shanghai Au9999 is
selected by default. Each Shanghai quote includes a 10-day trend (real
closes from the same tables, not interpolated). International rows have no
trend line — Sina's quote feed carries no history. The refresh interval
is adjustable in the panel — manual, 1, 5 or 15 minutes (default
1 minute, remembered across restarts); the daily jinjia68 tables are
re-fetched at most once an hour.

## Version history

- **1.1.3** — New colored rounded-square icon (gold ingots), larger
  refresh button, selectable refresh interval (manual / 1 / 5 / 15 min,
  default 1 min).
- **1.1.2** — Solid panel material (wallpaper no longer shows through);
  Chinese docs added ahead of the English section.
- **1.1.1** — Bilingual title/description, Chinese first in README.

- **1.0.4** — International rows moved to Sina live quotes (the jinjia68
  site had rate-limited the author's IP); intraday change vs the open.
- **1.0.3** — jinjia68 fetched at most once an hour, 30-minute backoff after
  a total failure.
- **1.0.2** — Per-row failure isolation, browser-like request headers,
  backoff after total failure.
- **1.0.1** — Yahoo Finance replaced (unreachable from mainland China);
  international rows moved to jinjia68 daily tables; trend lines added.
- **1.0.0** — First release.

## License

MIT. See [LICENSE](LICENSE).

- **1.1.4**：面板图标改图片渲染不再黑方块，窗口图标补尺寸

**v1.1.5**：图标改命名图标 ri:coins-line、窗口改 frameless（悬停置顶/关闭，同 Speedtest）。

- **1.1.5** — Named ri:coins-line icon and frameless window (hover pin/close, like Speedtest).
