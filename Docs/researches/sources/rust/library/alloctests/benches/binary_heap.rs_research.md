# Research: sources/rust/library/alloctests/benches/binary_heap.rs

## Purpose

`binary_heap.rs` contains benchmark functions for `std::collections::BinaryHeap`. It measures heap construction, mutation, sorted extraction, push/pop throughput, and `peek_mut` overhead.

## Important APIs/Data Structures

- Benchmarks use `BinaryHeap`, `test::{Bencher, black_box}`, and random shuffling via `rand::seq::SliceRandom`.
- `bench_find_smallest_1000` maintains a heap of the smallest 1000 values out of 100,000.
- `bench_peek_mut_deref_mut` stresses repeated assignment through `BinaryHeap::peek_mut`.
- Other benches cover `BinaryHeap::from`, `into_sorted_vec`, repeated `push`, and repeated `pop`.

## Control Flow

Each `#[bench]` prepares deterministic input, then calls `b.iter` for the measured loop. Randomized inputs use `crate::bench_rng()` for reproducibility. `black_box` prevents optimization from removing benchmarked state.

## Dependencies

The file depends on the benchmark harness from `benches/lib.rs`, the unstable `test` crate, `std::collections::BinaryHeap`, `rand`, and `Vec`.

## Integration Points

`benches/lib.rs` includes this module in the `allocbenches` target. It provides performance coverage for the allocation-backed heap collection in the standard library.

## Risks

Benchmark results can be sensitive to input sizes, deterministic shuffle quality, and whether `black_box` fully preserves work. `bench_peek_mut_deref_mut` intentionally forgets the guard to remove sift-down overhead, so it isolates a narrow implementation cost rather than full API behavior.

## Test/Build Signals

Signals include compiling under nightly bench features and running `allocbenches` with stable, repeatable timings. Functional assertions are minimal; regressions appear primarily as benchmark performance changes or harness failures.
