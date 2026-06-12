# Research: sources/llvm-project/third-party/benchmark/src/colorprint.h

## Purpose
Declares console color and formatting helpers used by the benchmark console reporter.

## Important APIs/Data Structures
Defines `LogColor` enum values and declares `FormatString`, `ColorPrintf`, and `IsColorTerminal`.

## Control Flow
No control flow is implemented here; callers format messages, optionally select a color, and ask whether stdout supports color.

## Dependencies
Depends on `<cstdarg>`, `<iostream>`, and `<string>`.

## Integration Points
Included by `benchmark.cc` for output-option selection and by `console_reporter.cc` for rendering colored rows.

## Risks
The variadic APIs require printf-compatible format strings and argument lists. Color decisions are stream-adjacent but `IsColorTerminal` specifically checks stdout, so custom streams may not match detection.

## Test/Build Signals
Signals include compilation of variadic overloads, colored console reporter output, and correct behavior with `--benchmark_color` settings.
