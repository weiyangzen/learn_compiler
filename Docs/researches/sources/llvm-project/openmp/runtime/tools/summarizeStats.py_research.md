# Research: sources/llvm-project/openmp/runtime/tools/summarizeStats.py

## Purpose

summarize OpenMP runtime statistics files into charts and derived CSV metrics.

## Important APIs and Data Structures

`readFile()`, `extractSI()`, pandas DataFrames, matplotlib radar/bar/pie helpers, and normalization/derived timer functions. Declared functions/classes/tests include `radar_factory`, `draw_poly_frame`, `draw_circle_frame`, `RadarAxes`, `fill`, `plot`, `set_varlabels`, `_gen_axes_patch`, `extractSI`, `readData`, `readTimers`, `readCounters`, `readFile`, `usefulValues`, `uselessValues`, `drawChart`.

## Control Flow

For each input stats file it parses timers and counters, normalizes counters by worker lifetime, creates radar/pie charts, computes derived timer percentages, and writes `derivedStats_*.csv`.

## Dependencies

Defines/macros: `draw_frame`. Python modules: `pandas as pd`, `numpy as np`, `re`, `sys`, `os`, `argparse`, `matplotlib`, `matplotlib`, `matplotlib.projections.polar`, `matplotlib.projections`.

## Integration Points

This script is used by OpenMP runtime build/test automation and shares helper behavior with sibling runtime tools.

## Risks

Parsing depends on external tool output formats and platform conventions. Error paths intentionally raise `ScriptError` so callers see nonzero exits rather than silently accepting bad artifacts.

## Test and Build Signals

Build signal is successful compilation of this source in its parent test/build context.
