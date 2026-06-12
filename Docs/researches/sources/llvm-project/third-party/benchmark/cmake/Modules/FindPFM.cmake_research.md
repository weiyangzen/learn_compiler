# Research: sources/llvm-project/third-party/benchmark/cmake/Modules/FindPFM.cmake

## Purpose

`FindPFM.cmake` locates libpfm for optional Google Benchmark performance-counter support.

## Important APIs and Data Structures

It defines `PFM_FOUND`, `PFM_LIBRARY`, `PFM_INCLUDE_DIR`, and imported target `PFM::libpfm`.

## Control Flow

CMake searches for library `pfm` and header `perfmon/pfmlib.h`, validates both as required variables, creates an imported target when found, and marks paths advanced.

## Dependencies

It depends on CMake find helpers and an installed libpfm development package.

## Integration Points

The benchmark top-level build calls `find_package(PFM REQUIRED)` when `BENCHMARK_ENABLE_LIBPFM` is ON.

## Risks

The imported target uses a raw library path and include directory with no version checks. Missing libpfm is fatal only when the option is enabled.

## Test and Build Signals

Signals include `PFM::libpfm` existing, benchmark sources compiling with `perfmon/pfmlib.h`, and link commands resolving libpfm symbols.
