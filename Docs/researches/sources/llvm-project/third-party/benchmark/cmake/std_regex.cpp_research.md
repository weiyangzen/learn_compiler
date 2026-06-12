# Research: sources/llvm-project/third-party/benchmark/cmake/std_regex.cpp

## Purpose

`std_regex.cpp` probes whether the C++ standard library's `<regex>` implementation is functional enough for Google Benchmark.

## Important APIs and Data Structures

It uses `std::regex`, `std::regex_constants::extended`, `std::regex_constants::nosubs`, `std::regex_search()`, and `std::string`.

## Control Flow

`main()` constructs a regex for lowercase letters followed by digits and returns zero only if `std::regex_search()` matches `test0159`.

## Dependencies

It depends on C++ standard library regex support.

## Integration Points

The benchmark CMake feature checks use this to define `HAVE_STD_REGEX` and select the standard regex backend when available.

## Risks

Some older standard libraries compile `<regex>` but fail at runtime or lack full behavior, which is why this is a run probe rather than compile-only in native builds.

## Test and Build Signals

Signals include successful compile/run and `HAVE_STD_REGEX` being defined.
