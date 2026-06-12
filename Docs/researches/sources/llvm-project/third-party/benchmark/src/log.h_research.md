# Research: sources/llvm-project/third-party/benchmark/src/log.h

## Purpose
Provides a tiny internal logging abstraction and verbosity gate used by checks, warnings, and debug tracing.

## Important APIs/Data Structures
Defines `LogType`, `LogLevel`, `GetNullLogInstance`, `GetErrorLogInstance`, `GetLogInstanceForLevel`, stream insertion overloads, and macro `BM_VLOG`.

## Control Flow
`BM_VLOG(level)` emits a prefix and returns the error log only when `level <= LogLevel()`, otherwise it returns a null log that discards streamed data. `CheckHandler` in `check.h` writes fatal diagnostics through `GetErrorLogInstance`.

## Dependencies
Depends on `<iostream>` and `<ostream>`. It locally detects C++11 support to delete copy operations when available.

## Integration Points
Used by runner iteration tracing, perf-counter warnings, fatal checks, and flag initialization. `benchmark.cc` sets `LogLevel()` from the `--v` flag.

## Risks
The file notes logging lacks locking, so concurrent benchmark threads can interleave output. The null-log path still type-checks streamed expressions and may evaluate side effects in operands before insertion. It intentionally avoids depending on `benchmark.h`.

## Test/Build Signals
Signals include `--v` controlled diagnostic output, fatal check logging, and quiet operation at default verbosity.
