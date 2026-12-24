# Horizontal Lines 80/20

A TradingView Pine Script v6 indicator that draws a clean horizontal price grid with 80/20 margin zones, mid-level lines, price labels, previous-day OHLC reference lines, and a previous-day range box — all from a single script.

---

## Features

### Horizontal Price Grid
Draws main horizontal lines above and below the nearest rounded price level (e.g. the nearest multiple of 100). The number of levels and the spacing interval are both configurable. Each line is colour-coded and displays a price label offset to the right.

### 80/20 Margin Zones
At each main level, two margin lines are drawn inward by a configurable offset (default 20 points). These mark the 80 and 20 zones within each price range — the same zones that institutional traders and price action strategies commonly reference.

### Mid Lines
A mid-level line is drawn halfway between consecutive main levels. Useful for identifying the 50% retracement point within each range. Can be toggled on or off independently.

### Price Labels
Every horizontal line (main, mid) gets a price label to the right of the current bar. Labels are stored in persistent arrays and fully rebuilt on each last bar, so they never stack up or duplicate over time.

### Daily OHLC Reference Lines
Optional lines for the previous day's Open, High, Low, and Close — each toggleable individually. Lines extend across the full chart with colour-coded labels:

| Level      | Colour  |
|------------|---------|
| Daily Open  | Green   |
| Daily Close | Red     |
| Daily High  | Maroon  |
| Daily Low   | Maroon  |

### Previous Day Range Box
A shaded box spanning the previous day's high-to-low range. The left edge is pinned to the previous session's open timestamp (works correctly on any chart timeframe). The box extends right to the chart edge and rebuilds automatically at the start of each new session. Border, fill colour, and label colour are all configurable.

---

## Inputs

| Input | Default | Description |
|---|---|---|
| Line Difference | 100 | Spacing between main horizontal levels |
| Number of Lines | 5 | How many levels to draw above and below |
| Up/Down Value | 20 | Offset for the 80/20 margin lines |
| Line Width | 2 | Thickness of the main lines |
| Margin Line Width | 1 | Thickness of the 80/20 margin lines |
| Mid Line Width | 1 | Thickness of the mid lines |
| Line Colour | Purple | Main line colour |
| Margin Line Colour | Orange | 80/20 margin line colour |
| Margin Mid Line Colour | Cyan | Mid line colour |
| Show Lines | true | Master toggle for the grid |
| Show Mid Line | true | Toggle mid lines |
| Show 80 Line | true | Toggle 80 margin lines |
| Show 20 Line | true | Toggle 20 margin lines |
| Show Labels | true | Toggle price labels on all lines |
| Label Offset | 10 | Bars to the right where labels are placed |
| Show Daily Open/Close/High/Low | false | Individual toggles for OHLC reference lines |
| Show Box | true | Toggle the previous day range box |
| Fill Color | Red (95% transparent) | Box fill colour |
| Border Color | Red | Box border colour |
| Border Width | 1 | Box border thickness |
| Label Color | Red | PDH / PDL label colour |

---

## How It Works

The script calculates the nearest rounded price level using:

```
roundOfPrice = math.floor(close) - math.floor(close) % incval
```

From this anchor, it steps up and down by the configured interval for each level. All drawing happens inside a `barstate.islast` block so lines and labels are only created on the final bar, keeping resource usage low regardless of history length.

The previous-day range box uses `request.security` with `lookahead_on` to get confirmed previous-day values without repainting, and `timeframe.change('D')` to detect new sessions reliably across all chart timeframes.

---

## Requirements

- TradingView with Pine Script v6 support
- Works on any symbol and any chart timeframe

---

## License

Mozilla Public License 2.0 — see [LICENSE](./LICENSE).

---

## Changelog

See [CHANGELOG.md](./CHANGELOG.md).
