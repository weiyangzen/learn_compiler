# Research: sources/ninja/src/status_printer.cc

## Purpose
Implements human-readable build progress reporting, status format expansion, ETA prediction, colored failures, and subprocess output handling.

## Important APIs/Data Structures
- `Status::factory` returns `StatusPrinter`.
- `StatusPrinter` counters track started, finished, total, running edges, elapsed wall time, CPU time, and ETA data.
- `StatusFormatEnv` evaluates `--status` Ninja-style variables.
- `SlidingRateInfo` computes current edge rate over the last `-j` updates.

## Control Flow
Construction selects `--status`, `NINJA_STATUS`, or default formatting. Plan callbacks update totals and ETA-known sets. Start callbacks print status and lock console edges. Finish callbacks update timing, unlock console, print failures/output, strip ANSI color when needed, and maintain running counts. Formatting supports both `%` placeholders and `$variable` status formats.

## Dependencies
Depends on build config, edges, lexer/eval strings, line printer, debug/explanation utilities, exit status, and platform stdout mode helpers.

## Integration Points
Used by `ninja.cc` for all normal builds and by build internals through the `Status` interface.

## Risks
ETA heuristics can mislead when prior timings differ greatly. Formatting errors call `Fatal`. Output color handling must avoid corrupting non-terminal logs. Console lock ordering is important for console-pool edges.

## Test/Build Signals
`status_test.cc` covers basic placeholder replacement and elapsed formatting. Manual signals include `--status`, `NINJA_STATUS`, quiet/verbose modes, colored failures, and console rules.
