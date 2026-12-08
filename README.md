# AquaSentinel

Software-only detection of hidden water leaks from hourly meter readings.

**Live demo:** https://elmawso3a.github.io/ISEFaquasentinel/

## Method
1. Fill each missing reading from the nearest readings before and after it.
2. Subtract a fixed hourly baseline profile.
3. Accumulate persistent excess (CUSUM): add `r - 1.6` when `r > 2`, otherwise subtract 5 (not below 0).
4. Flag the hour when the score reaches 12.

The dashboard compares this with a fixed threshold of 25 L/h.

## Features
- Simulation lab with four scenarios and hour-by-hour replay
- CSV analysis (`timestamp,flow_rate`, one row per hour) with result export
- Benchmark over 500 seeded runs per scenario, computed in the browser
- Step-by-step guide to narrow down the leak area by closing valves and reading the meter
- English and Arabic, printable report

## Limitations
- Results come from synthetic data built around the same profile the detector expects; they do not show real-home performance.
- The baseline is fixed and does not yet learn from a household's history.

## Run
Open `index.html` in a browser. There is no build step.
