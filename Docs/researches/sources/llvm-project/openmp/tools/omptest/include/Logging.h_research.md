# Research: sources/llvm-project/openmp/tools/omptest/include/Logging.h

## Purpose
This header declares ompTest logging levels, formatting options, helper functions, and the thread-safe `Logger` class.

## Important APIs/data structures
`logging::Level` covers diagnostic severity plus special formatting categories for expected, observed, and offending events. `FormatOption` models terminal escape options. APIs include `to_string`, `getFormatSequence`, `format`, `Logger::log`, `Logger::logEventMismatch`, and setters/getters for level and formatting.

## Control flow
The declaration exposes a logger that filters messages by minimum level, optionally formats output, and serializes output with a mutex. Event mismatch overloads accept one offending event or an expected/observed pair.

## Dependencies
It includes `OmptAssertEvent.h`, iostream, map, mutex, set, sstream, and string. It depends on `OmptAssertEvent` accessors for event names, expected states, and stringification.

## Integration points
`OmptAsserter` owns a shared logger and assertion macros can adjust its log level or formatting. `Logging.cpp` implements environment-based color configuration and mismatch rendering.

## Risks
The logger stores an output stream by reference, so the stream must outlive the logger. Formatting uses terminal escape sequences and may be inappropriate for non-terminal consumers unless disabled.

## Test/build signals
Build success requires the assertion event declarations. Runtime signals are assertion mismatch logs and optional colored output controlled by logger configuration and environment.
