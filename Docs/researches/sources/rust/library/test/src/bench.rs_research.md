# Research: sources/rust/library/test/src/bench.rs

## Purpose
Implements libtest microbenchmark execution, sample collection, formatting, and the public `Bencher`/`black_box` surface.

## Important APIs/data structures
Public APIs include `black_box`, `Bencher`, `BenchSamples`, `fmt_bench_samples`, `iter`, `benchmark`, and `run_once`. `Bencher` tracks `BenchMode`, optional `stats::Summary`, and public `bytes`.

## Control flow
`Bencher::iter` either runs once in single mode or calls `iter` for adaptive sampling. `iter` estimates iterations for about 1 ms, gathers 50 samples, winsorizes outliers, compares 1x and 5x runs, and stops after convergence or 3 seconds. `benchmark` captures output, catches panics, converts summaries to `TrBench`, and sends `CompletedTest`.

## Dependencies
Depends on `stats`, `CompletedTest`, `BenchMode`, `TestResult`, `TestDesc`, `TestId`, output capture, panic catching, and timers.

## Integration points
Called from `types::RunnableBench::run` and from benchmark-as-test adapters.

## Risks
Timing is sensitive to scheduler noise and clock precision. `bytes * 1000 / ns_iter` assumes positive median. Missing `iter` yields a zero-sample bench result rather than an error.

## Test/build signals
Covered by benchmark tests in `src/tests.rs` and stats tests for sample calculations.
