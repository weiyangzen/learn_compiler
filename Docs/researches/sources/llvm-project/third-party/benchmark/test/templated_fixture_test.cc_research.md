# Research: sources/llvm-project/third-party/benchmark/test/templated_fixture_test.cc

## Purpose
This file verifies that templated benchmark fixtures can be defined and registered through the Google Benchmark fixture macros.

## Important APIs/data structures
`MyFixture<T>` derives from `::benchmark::Fixture` and stores fixture-local `T data`. The macros under test are `BENCHMARK_TEMPLATE_F`, `BENCHMARK_TEMPLATE_DEFINE_F`, `BENCHMARK_REGISTER_F`, and `BENCHMARK_MAIN`.

## Control flow
The source defines one inline templated fixture benchmark for `int` and one separately defined/registered benchmark for `double`. Each benchmark increments fixture data inside the benchmark loop. `BENCHMARK_MAIN` supplies the executable entry point.

## Dependencies
It depends on `benchmark/benchmark.h`, plus standard `<cassert>` and `<memory>` includes. There are no custom reporters or output harness dependencies.

## Integration points
This test protects macro expansion and registration paths for users who write fixture benchmarks with template parameters. It covers both single-step and define-then-register styles.

## Risks
The benchmark bodies only check that registration and execution compile/run; they do not assert values or fixture setup/teardown order. Macro API changes can break source compatibility even if runtime behavior is unchanged.

## Test/build signals
Passing means templated fixture macro syntax still builds and executes. Build failures are the main signal, usually pointing to macro or fixture API regressions.
