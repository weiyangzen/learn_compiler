# Research: sources/llvm-project/openmp/tools/omptest/src/Logging.cpp

## Purpose
This source implements ompTest logging, including level names, terminal formatting, environment-controlled color output, and event mismatch diagnostics.

## Important APIs/data structures
It implements `Logger`, `logging::to_string`, `getFormatSequence`, two `format` overloads, `log`, two `logEventMismatch` overloads, and logging level/format setters. `AggregatedFormatOptions` maps log/event categories to terminal formatting options.

## Control flow
The constructor optionally overrides formatting from `OMPTEST_LOG_COLORED` via `getBoolEnvironmentVariable` and flushes the output stream. Logging methods lock `LogMutex`, filter by minimum level, then print either formatted or plain output. Mismatch methods include offending or expected/observed event names and stringified events.

## Dependencies
It includes `Logging.h` and `EnvHelper.h`, and depends on `OmptAssertEvent` accessors and `to_string(ObserveState)`.

## Integration points
Asserters use a shared `Logger` for assertion failures. Macros in `AssertMacros.h` can set log level and formatting through asserter log accessors.

## Risks
`getFormatSequence` and `format` initialize stringstreams with an escape prefix and also write the prefix, which may duplicate escape introducers in output. Environment parsing only recognizes specific boolean strings.

## Test/build signals
Runtime logs should serialize cleanly from concurrent callbacks. Setting `OMPTEST_LOG_COLORED=0` should disable escape formatting.
