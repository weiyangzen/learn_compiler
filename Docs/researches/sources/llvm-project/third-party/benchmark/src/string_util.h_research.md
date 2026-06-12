# Research: sources/llvm-project/third-party/benchmark/src/string_util.h

## Purpose
This header declares small string and numeric formatting utilities used throughout the benchmark library.

## Important APIs/Data Structures
It exports `HumanReadableNumber`, `StrFormat`, `StrSplit`, variadic template `StrCat`, and conversion aliases or Android fallback declarations for `stoul`, `stoi`, and `stod`. `StrCatImp` is the recursive stream insertion helper.

## Control Flow
`StrCat` streams all arguments into an `ostringstream` using perfect forwarding and returns the accumulated string. `StrFormat` has compiler format attributes where available. Conversion APIs either re-export `std` functions or route to local implementations on Android GNU STL.

## Dependencies
The header includes string/stream/vector utilities, public benchmark declarations for `Counter::OneK`, export macros, checks, and internal macro definitions.

## Integration Points
Benchmark registration, sysinfo paths, reporter formatting, and tests use this header for path building, formatting, and parsing.

## Risks
`StrCat` relies on stream insertion operators and can silently produce locale-sensitive text for some types. The header exposes conversion names in namespace `benchmark`, so callers should use the namespace-qualified functions consistently.

## Test/Build Signals
`string_util_gtest` covers conversion and split behavior; output-driven tests exercise formatting substitutions and reporter-visible strings.
