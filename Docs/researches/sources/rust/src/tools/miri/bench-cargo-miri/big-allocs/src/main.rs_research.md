# Research: sources/rust/src/tools/miri/bench-cargo-miri/big-allocs/src/main.rs

## Purpose

This benchmark repeatedly creates and drops very large `Vec<u8>` capacities to exercise Miri allocation metadata paths without forcing the host to touch the full memory contents.

## Important APIs and Data Structures

The only important API is `Vec::<u8>::with_capacity`, wrapped in `drop`. The key data structure is the vector allocation record created for a 512 MiB capacity.

## Control Flow

`main` loops 20 times, allocates a vector with capacity `512 * 1024 * 1024`, and immediately drops it. The comments explain that the allocation size is capped to avoid CI allocation failure while still making allocator overhead visible.

## Dependencies

It depends only on Rust's standard `Vec` implementation and the benchmark crate's standard-library environment.

## Integration Points

The file integrates with Miri's allocation representation, provenance bookkeeping, and garbage collection or allocation-copy avoidance optimizations. It is run through the cargo-miri benchmark harness.

## Risks

Increasing the capacity or iteration count can produce real host allocation pressure or CI failures. Reducing them too far can hide the regression signal behind interpreter startup time.

## Test and Build Signals

Signals are successful completion under `cargo run --locked` and `./miri bench`. Performance regressions show up as disproportionate time spent in allocation handling rather than user code.
