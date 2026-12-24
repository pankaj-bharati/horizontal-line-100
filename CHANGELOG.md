# Changelog

All notable changes to **Horizontal Lines 80/20** will be documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [Unreleased] — 1.3.1

### Changed

- **Fire Strategy refactor** — consolidated all inputs into two named groups (`First Candle Levels`, `VWAP Settings`); merged the two separate gap detection blocks into a single `if / else if` branch since gap up and gap down are mutually exclusive.
- **Comments** — added explanations for why `high[1]` gives the previous session boundary, why `na(candleHigh)` locks to the first qualifying candle, the ESD anchor edge case, and VWAP as a directional bias filter.
- **Dead code removed** — dropped redundant `if not na()` guards before `line.delete` and `box.delete`; renamed `src` to `vwapSrc` to avoid shadowing Pine's built-in identifier.
- **VWAP plot** — increased line width to 2 px for consistency with the rest of the script.

---

## [Unreleased] — 1.3.0

### Added

- **Fire Strategy** (`fire-strategy.pine`) — gap up/down first-candle levels indicator. Detects whether the market opens above the previous day's high (gap up) or below the previous day's low (gap down), then marks the high and low of the first confirming candle (first red candle on a gap up, first green candle on a gap down) with extend-right lines. Line color, width, and style (solid/dashed/dotted) are all configurable. Includes a built-in anchored VWAP with configurable anchor period.

---

## [Unreleased] — 1.2.0

### Added

- **KAMA + VWAP combined script** (`kama-combined-and-vwap.pine`) — new indicator file combining two KAMA instances and a full VWAP into a single overlay.
- **KAMA 1 (10/2/30)** — faster Kaufman Adaptive Moving Average; color `#ab47bc`, 2 px, fully configurable ER/fast/slow lengths and source.
- **KAMA 2 (10/5/50)** — slower Kaufman Adaptive Moving Average; color `#e65100`, 2 px, independently configurable.
- **VWAP** — anchored VWAP using the native TradingView implementation; supports all anchor periods (Session, Week, Month, Quarter, Year, Decade, Century, Earnings, Dividends, Splits); color `#5b9cf6`, 3 px. Hides on daily-and-above timeframes when toggled.

---

## [Unreleased] — 1.1.0

### Added

- **Script header** — structured description block at the top of the file covering what the indicator does, a summary of every feature group, and usage guidance for different instrument types.

### Fixed

- **`drawPrevDayRangeBox()` call** — resolved *"Too many arguments, expected at most 11, found 16"* compiler error by converting the positional call-site to fully named arguments, eliminating the parser ambiguity on multi-line UDF calls.

### Changed

- **500-level highlight** — main horizontal lines whose price is an exact multiple of 500 are now drawn in red at 3 px width, making key round-number levels stand out from the standard grid.
- **Inputs consolidated** — all inputs moved into a single block at the top of the file; previously split across three separate locations.
- **Dead code removed** — dropped unused variable declarations: `toadd` (redundant alias for `incval`), `background`, `line1`, `line2`.
- **Comments** — stripped restatement comments and decorative separator lines; kept only comments that explain non-obvious decisions (lookahead rationale, `xloc.bar_time` motivation, CE10235 type constraint, 500-line budget).
- **Minor cleanups** — `for i = 0 to n by 1` simplified to `for i = 0 to n`; OHLC `line.new()` calls switched from named to positional arguments.

---

## [1.0.0] – 2025-01-01

### Added

- **Horizontal grid lines** drawn above and below the rounded price level at a configurable interval (`Line Difference`, default 100 points). Up to `Number of Lines` levels are drawn in both directions from the current price.
- **80/20 margin lines** offset inward from each main level by a configurable `Up/Down Value` (default 20 points), drawn in orange to highlight the 80 and 20 zones within each range.
- **Mid lines** at the halfway point between consecutive main levels, drawn in cyan, toggleable via `Show Mid Line`.
- **Price labels** rendered to the right of every horizontal line (main, mid) showing the exact price. Offset is configurable via `Label Offset`. All labels are managed in persistent arrays and rebuilt cleanly on the last bar to prevent duplication.
- **Daily OHLC reference lines** (Previous Day Open, High, Low, Close) each individually toggleable. Lines extend to the right edge of the chart with colour-coded labels (green = Open, red = Close, maroon = High/Low).
- **Previous Day Range Box** spanning the full previous session from open timestamp to the current bar, extending right. Displays PDH and PDL price labels at the right edge. Fully configurable fill colour, border colour, border width, and label colour. Rebuilds automatically at the start of each new session using `timeframe.change('D')` for reliable detection across all chart timeframes.
- Full **Pine Script v6** compatibility (`@version=6`), including `max_lines_count = 500` and `max_labels_count = 500` to support dense grids.
- All inputs organised with clear titles; colour pickers for every line type.
