# Research: sources/llvm-project/third-party/benchmark/test/cxx03_test.cc

## Purpose
This test ensures the benchmark public API remains usable when compiled as C++03.

## Important APIs/Data Structures
It uses old-style `KeepRunning`, `ArgPair`, `RangePair`, `BENCHMARK_TEMPLATE`, `BENCHMARK_TEMPLATE1`, `BENCHMARK_TEMPLATE2`, template fixtures, and user counters.

## Control Flow
Preprocessor checks fail compilation if the file is compiled as C++11 or if the library defines `BENCHMARK_HAS_CXX11`. Benchmarks then exercise C++03-compatible registration APIs and state loops.

## Dependencies
It depends on C++03-compatible public benchmark headers, assertions, and no initializer-list support.

## Integration Points
This protects ABI/API compatibility for users building older dialects, especially legacy range and template registration macros.

## Risks
The test is skipped on MSVC-like compilers in CMake because they cannot reliably force C++98/03. LTO and libstdc++ dialect differences require special warning suppression in CMake.

## Test/Build Signals
`CMakeLists.txt` sets `CXX_STANDARD 98` for this target and registers `cxx03` when supported.
