# Research: sources/ninja/src/status_test.cc

## Purpose
Tests selected progress status formatting behavior for `StatusPrinter`.

## Important APIs/Data Structures
- `BuildConfig` and `StatusPrinter`.
- `FormatProgressStatus` placeholder expansion.

## Control Flow
Tests construct a default status printer, reset build counters, and assert exact expansion for escaped percent, elapsed seconds, elapsed human-readable time, and core counters.

## Dependencies
Depends on `status.h` and `test.h`; `status.h` pulls the concrete printer in this build configuration.

## Integration Points
Protects user-visible `NINJA_STATUS` style formatting used by `status_printer.cc`.

## Risks
Coverage is narrow: ETA, rates, predicted progress, `--status` variable expansion, colors, and output printing are not covered here.

## Test/Build Signals
Passing `StatusFormatElapsed` and `StatusFormatReplacePlaceholder` indicates the legacy placeholder formatter preserves core behavior.
