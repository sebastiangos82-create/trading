# CLAUDE.md - Trading Repository Guide

## Project Overview

This is a **trading** repository containing Pine Script indicators and strategies for TradingView. The project focuses on technical analysis tools, including swing detection, trend analysis, and market structure visualization.

## Repository Structure

```
trading/
├── CLAUDE.md              # This file - AI assistant guide
├── indicators/            # Pine Script indicators (.pine)
│   └── swing_drawing.pine # Swing high/low detection and drawing
├── strategies/            # Pine Script trading strategies (.pine)
└── README.md              # Project documentation
```

## Language & Platform

- **Language**: Pine Script (TradingView's scripting language)
- **Platform**: TradingView (https://www.tradingview.com)
- **Pine Script version**: v6 (latest)

## Development Workflow

### Creating/Editing Scripts
1. Write or edit `.pine` files in the appropriate directory (`indicators/` or `strategies/`)
2. Copy the script content into TradingView's Pine Editor for testing
3. Validate compilation and visual output on charts
4. Commit working scripts back to this repository

### File Organization
- **`indicators/`** - Standalone indicators that overlay on charts or appear in separate panes (e.g., swing detection, moving averages, oscillators)
- **`strategies/`** - Full trading strategies with entry/exit logic and backtesting capability

## Coding Conventions

### Pine Script Style
- Use Pine Script **v6** syntax (`//@version=6`)
- Use `indicator()` for indicators, `strategy()` for strategies
- Prefix input variables with descriptive names (e.g., `swingLength`, `showLabels`)
- Use `input.*()` functions for all configurable parameters
- Add `overlay=true` when the indicator draws on the price chart
- Group related inputs using `group` parameter

### Naming Conventions
- Files: `snake_case.pine` (e.g., `swing_drawing.pine`)
- Variables: `camelCase` (e.g., `swingHigh`, `isNewSwing`)
- Constants: `UPPER_CASE` (e.g., `MAX_LOOKBACK`)
- Functions: `camelCase` (e.g., `detectSwing()`, `drawLine()`)

### Code Structure (per script)
1. Version declaration and indicator/strategy header
2. Input parameters
3. Calculation logic
4. Plotting / drawing logic

### Comments
- Add a header comment block describing the indicator/strategy purpose
- Comment complex calculation logic
- Do not over-comment obvious Pine Script idioms

## Key Pine Script Patterns

### Swing Detection
- Use `ta.pivothigh()` and `ta.pivotlow()` for swing identification
- Swings confirm after N bars (lookback period) pass
- Draw with `line.new()` and `label.new()` for visualization

### Common Built-in References
- `high`, `low`, `close`, `open` - price data
- `bar_index` - current bar number
- `ta.*` - technical analysis functions
- `math.*` - mathematical functions
- `color.*` - color utilities

## Testing

- All scripts must compile without errors in TradingView Pine Editor
- Test indicators on multiple timeframes (1m, 5m, 15m, 1H, 4H, 1D)
- Test on different instruments (stocks, crypto, forex) when applicable
- Verify visual output matches expected behavior

## Important Notes

- Pine Script runs on every bar, from left to right on the chart
- Variables are recalculated on each bar unless explicitly stored
- Use `var` keyword to persist variable values across bars
- Use `varip` for variables that persist across real-time bar updates
- Arrays and lines have a default limit (consult Pine Script docs for current limits)
- TradingView has execution time and memory limits for scripts
