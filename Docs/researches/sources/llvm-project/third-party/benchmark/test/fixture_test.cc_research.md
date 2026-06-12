# Research: sources/llvm-project/third-party/benchmark/test/fixture_test.cc

## Purpose
This test validates benchmark fixture setup, teardown, and data lifetime for both macro styles and threaded registrations.

## Important APIs/Data Structures
`MyFixture` derives from `benchmark::Fixture` and owns a `std::unique_ptr<int> data`. It uses `BENCHMARK_F`, `BENCHMARK_DEFINE_F`, and `BENCHMARK_REGISTER_F`.

## Control Flow
Fixture `SetUp()` allocates data on thread index 0, `TearDown()` resets it, and the destructor asserts cleanup. Benchmarks assert the data exists and has value 42, then one registration runs single-threaded and another uses `ThreadPerCpu()`.

## Dependencies
The file depends on assertions, memory utilities, and `benchmark/benchmark.h`.

## Integration Points
It tests the public fixture API and internal lifecycle handling for per-benchmark state in normal and multi-threaded runs.

## Risks
Shared fixture data is only allocated by thread 0; correctness depends on runner ordering and fixture semantics. `ThreadPerCpu()` behavior depends on detected CPU count.

## Test/Build Signals
CMake registers `fixture_test` with `--benchmark_min_time=0.01s`.
