# Changelog

All notable changes to **Horizontal Lines 80/20** will be documented in this file.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [1.1.0] – 2025-07-25

### Fixed

- **`label.new()` argument style** — all 10 calls across the script were using mixed positional and named arguments (`label.new(x, y, text = ..., ...)`). Converted every call to fully named arguments (`label.new(x = ..., y = ..., text = ..., ...)`) to resolve the *"Too many arguments, expected at most 13"* warning raised by Pine Script linters and editor extensions.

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
