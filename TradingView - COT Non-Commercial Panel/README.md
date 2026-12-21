# COT Non-Commercial Panel (TradingView, Pine Script v6)

Info panel for ES / NQ / GC (and MES / MNQ / MGC) charts showing the CFTC Legacy COT
Non-Commercial (large speculator) positioning, the same stat as Tradingster's legacy pages
(e.g. https://www.tradingster.com/cot/legacy-futures/209742).

Panel rows:
- Buyers (longs) / Sellers (shorts): open positions and this week's change (added/closed, opened/covered)
- Net (long - short), weekly change, last 4 weeks
- Specs flow (week): SPECS NET BUYING / SELLING, size percentile vs. history, net-flip flag
- Price over the report week (Tuesday to Tuesday) with read: buying into weakness / selling into strength / confirmed
- Price since report (not yet in the COT data)
- Week outlook: rule-based label (BEARISH/BULLISH lean or strong, FRAGILE, SQUEEZE RISK, CONSTRUCTIVE, WEAKENING, NEUTRAL)

Data: TradingView's COT feed via `TradingView/LibraryCOT/6`, futures only.
ES uses E-mini S&P (13874A) by default; setting "use Consolidated report" switches ES/NQ to 13874+ / 20974+.

Install: Pine Editor -> paste `cot_noncommercial_panel.pine` -> Save -> Add to chart.

Notes:
- Positions are as of Tuesday, released Friday (holiday weeks can shift to Monday; the panel flags reports older than 10 days).
- Verified on 2026-11-22 against Tradingster's 2026-11-17 legacy reports for NQ (209742), ES (13874A) and GC (088691).
- Outlook rules are a transparent default and have not been backtested. Context only, not an entry signal.
