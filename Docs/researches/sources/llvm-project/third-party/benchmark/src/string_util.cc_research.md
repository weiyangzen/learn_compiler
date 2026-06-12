# Research: sources/llvm-project/third-party/benchmark/src/string_util.cc

## Purpose
This source implements formatting helpers for benchmark output, including human-readable numeric prefixes, printf-style string formatting, string splitting, and Android GNU STL replacements for missing conversion functions.

## Important APIs/Data Structures
Public functions are `HumanReadableNumber`, `StrFormat`, `StrSplit`, and conditional `stoul`, `stoi`, `stod`. Internal unit arrays map SI/IEC large prefixes and SI small prefixes; `ToExponentAndMantissa` chooses scaled mantissas and exponents.

## Control Flow
Numeric formatting scales values by 1000 or 1024 until they fit the display threshold, then appends a prefix. `StrFormat` first tries a 256-byte stack buffer via `vsnprintf`, then allocates the exact needed size. `StrSplit` returns empty for empty input and otherwise preserves empty fields between delimiters.

## Dependencies
The file depends on `string_util.h`, `<array>`, `<cmath>`, `<cstdarg>`, `<cstdio>`, `<memory>`, `<sstream>`, `arraysize.h`, and `benchmark/benchmark.h`.

## Integration Points
Reporters use these helpers for readable counters, load averages, benchmark names, and test output. Command-line and sysinfo code use the conversion aliases or replacements.

## Risks
Human-readable scaling depends on precision thresholds and can change visible output if adjusted. Android fallback conversion functions throw exceptions and have some historical message text that says `stoul` even in `stoi`/`stod` paths.

## Test/Build Signals
`string_util_gtest` is registered by `CMakeLists.txt`. Many output tests indirectly validate `StrFormat` and human-readable values through reporter regexes.
