# Precious Metals · 贵金属 for Metrix.Bar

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
trend line — Sina's quote feed carries no history. Quotes refresh every
minute; the daily jinjia68 tables are re-fetched at most once an hour.

## Version history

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
