# Research: sources/ninja/src/status_printer.h

## Purpose
Declares the concrete `Status` implementation that prints build progress to stdout.

## Important APIs/Data Structures
- `StatusPrinter` overrides all `Status` callbacks.
- Progress counters and ETA prediction fields store plan/build state.
- `LinePrinter` handles terminal output.
- `progress_status_format_` and `status_eval_` represent legacy `%` and newer `$var` status formats.
- `SlidingRateInfo` tracks recent completion rate.

## Control Flow
The class receives build events, updates counters, recalculates prediction data, formats a status prefix, and prints command descriptions or full commands.

## Dependencies
Includes `eval_env.h`, `exit_status.h`, `explanations.h`, `line_printer.h`, and `status.h`.

## Integration Points
Instantiated by `Status::factory` in `status_printer.cc`, used by `ninja.cc` and `Builder`.

## Risks
The object stores a reference to `BuildConfig`, so config lifetime must exceed the printer. Mutable rate state is updated from logically const format methods.

## Test/Build Signals
`status_test.cc` directly constructs `StatusPrinter` and validates format output; build runs validate event callback behavior.
