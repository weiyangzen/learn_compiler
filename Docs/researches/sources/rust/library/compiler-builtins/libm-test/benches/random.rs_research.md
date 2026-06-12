# Research: sources/rust/library/compiler-builtins/libm-test/benches/random.rs

## Purpose

This Criterion benchmark driver compares libm crate routines and optional musl routines over random generated inputs.

## Important APIs/Data Structures

`BENCH_ITER_ITEMS` adjusts for `short-benchmarks`. `MuslExtra` carries an optional musl function and an i586 skip flag. Callback macros `musl_rand_benches` and `run_callback` generate per-operation benchmark functions and invoke them.

## Control Flow

For each operation, `bench_one` builds random cases, optionally validates crate results against musl before timing, benchmarks the crate routine, and benchmarks musl when available. Macro `fn_extra` maps operations unsupported by musl to `None` and marks i586 exp functions to skip sanity comparison.

## Dependencies

Dependencies are Criterion, libm-test random generation and validation traits, optional musl wrappers, paste, and `libm_macros`.

## Integration Points

It integrates operation metadata with benchmark generation and musl comparison coverage under feature flags.

## Risks

Benchmarks can panic during pre-validation if musl and crate behavior differ unexpectedly. Unsupported operations must remain listed in the `None` mapping or macro expansion will reference missing musl wrappers.

## Test/Build Signals

Signals are successful `cargo bench -p libm-test --bench random --features walltime` and short benchmark runs for CI-like smoke coverage.
