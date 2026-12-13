![Algochowk Banner](assets/banner.svg)

# Algochowk — AI Trading Research Assistant

**Focus:** Understand the question -> Structure it as an experiment -> Identify missing information -> Present the experiment cleanly.

**Live App:** [https://punith2412.github.io/Algochowk/](https://punith2412.github.io/Algochowk/)

![App Preview](assets/preview.svg)

## How to run

Open `index.html` in any modern browser.
No build step, no server required.

## What it does

1. **Understand** — Extracts instrument, direction, entry condition, timeframe, filters, holding period, exit, and the user's goal from natural language.
2. **Flag missing info** — Explicitly asks the user to clarify important parameters instead of inventing them.
3. **Structure** — Produces a clean, readable experiment card that can be handed to a backtesting engine.
4. **Export** — One-click JSON export of the structured experiment (bonus).

## Example flow

User types:
"Does buying NIFTY after a 1% fall work better during high-volatility periods?"

System extracts:
- Instrument: NIFTY
- Entry: falls >= 1%
- Filter: High volatility periods
- Goal: Does it have a positive edge?
