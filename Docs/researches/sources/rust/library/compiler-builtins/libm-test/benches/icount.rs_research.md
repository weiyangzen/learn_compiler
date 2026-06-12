# Research: sources/rust/library/compiler-builtins/libm-test/benches/icount.rs

## Purpose

This benchmark driver uses gungraun to run instruction-count-style benchmarks for every operation in the API list.

## Important APIs/Data Structures

`BENCH_ITER_ITEMS` controls generated input count. The `icount_benches` callback macro creates per-operation setup functions and benchmark functions. `library_benchmark_group!` registers an exhaustive sorted benchmark list.

## Control Flow

`libm_macros::for_each_function!` emits setup and bench functions. Each setup builds a `CheckCtx` using spaced generation and collects cases. Each benchmark black-boxes the operation routine and calls it for each generated input. The explicit benchmark group lists all generated benchmark functions under verify markers.

## Dependencies

Dependencies are nightly f16/f128, gungraun, paste, libm support parsing imports, libm-test generators and operation traits, and the update-api-list tidy markers.

## Integration Points

It integrates with `api-list-common` through macro expansion and with `update-api-list/tests/all.rs` through `verify-apilist` and `verify-sorted` blocks.

## Risks

The explicit benchmark registration list can drift from generated operations, so marker checks are essential. Gungraun requires local runner/Valgrind support and nightly float features.

## Test/Build Signals

Signals are successful `cargo bench -p libm-test --bench icount --features icount` and passing tidy checks for the benchmark list.
