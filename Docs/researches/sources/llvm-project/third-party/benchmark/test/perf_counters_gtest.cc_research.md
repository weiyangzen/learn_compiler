# Research: sources/llvm-project/third-party/benchmark/test/perf_counters_gtest.cc

## Purpose
This gtest suite validates the internal performance-counter API across initialization, invalid inputs, snapshot reads, reopen behavior, hardware limits, measurements, and multithreaded workloads.

## Important APIs/Data Structures
It uses `PerfCounters`, `PerfCounterValues`, `PerfCountersMeasurement`, generic event names `CYCLES` and `INSTRUCTIONS`, gmock matchers, and helper functions `do_work` and `measure`.

## Control Flow
Tests skip when counters are unsupported. Supported paths initialize the subsystem, create counters, snapshot values, filter invalid names, open multiple counter objects, start/stop measurement wrappers, run worker threads under active counters, and check elapsed counter ratios.

## Dependencies
The file depends on `perf_counters.h`, gtest, gmock, random number generation, threads, and platform PMU support.

## Integration Points
It directly targets the perf-counter layer used by `--benchmark_perf_counters` and reporter counter output.

## Risks
The suite is hardware- and permission-sensitive. Some expectations are deliberately broad because CPU scheduling and available PMU counters vary across platforms.

## Test/Build Signals
CMake registers `perf_counters_gtest` when gtest tests are enabled; unsupported platforms skip most runtime assertions.
