# Research: sources/llvm-project/third-party/benchmark/test/perf_counters_test.cc

## Purpose
This output test verifies that requested perf counters appear in benchmark results and that pause/resume regions do not overcount instructions.

## Important APIs/Data Structures
It declares `FLAGS_benchmark_perf_counters`, uses `PerfCounters::kSupported`, `PerfCounters::Initialize`, output-test result checkers, and benchmarks `BM_Simple`, `BM_WithoutPauseResume`, and `BM_WithPauseResume`.

## Control Flow
If perf counters are unsupported, `main()` exits successfully. Otherwise it sets counters to `CYCLES,INSTRUCTIONS`, runs output tests, records instruction counts from CSV output, and checks both counts exceed the workload size while paused work adds less than 50% overhead.

## Dependencies
The file depends on `commandlineflags.h`, `perf_counters.h`, benchmark APIs, `output_test.h`, and internal checks.

## Integration Points
It tests the end-to-end path from command-line perf-counter selection through runner measurement and reporter output.

## Risks
Instruction counts are hardware- and compiler-sensitive, so thresholds are broad. Unsupported PMU environments are treated as a successful no-op.

## Test/Build Signals
CMake registers `perf_counters_test` as an output test with `--benchmark_perf_counters=CYCLES,INSTRUCTIONS`.
