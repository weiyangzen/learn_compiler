# Research: sources/rust/library/alloctests/benches/vec.rs

## Purpose
Provides broad performance coverage for `Vec`: allocation, construction, extension, cloning, in-place collection, iterator specialization, transmute-like collection, chaining, reverse extension, deduplication, retain, flat-map collection, and `next_chunk` iteration.

## Important APIs/Data Structures
Uses many `#[bench]` functions, helpers `do_bench_*`, macro `bench_in_place!`, unsafe helper `vec_cast`, local `Droppable`, and dedup helpers around `partition_dedup` and `Vec::dedup`. Public APIs under measurement include `Vec::new`, `with_capacity`, `from_iter`, `extend`, `extend_from_slice`, `clone_from`, `collect`, `retain`, `dedup`, and iterator adapters.

## Control Flow
The file creates template data outside timed loops, then repeatedly clones, clears, extends, collects, filters, or deduplicates vectors. Size-parametrized helpers fan out to multiple benchmark cases. In-place collection benches intentionally consume vectors through iterators to test specialization and allocation reuse paths.

## Dependencies
Depends on `std::iter::repeat`, `rand::RngCore`, `test::{Bencher, black_box}`, and nightly vector/slice features enabled by the bench crate. It also uses unsafe memory operations in focused microbenchmarks.

## Integration Points
This is the main `Vec` performance surface in `alloctests`, linked to `alloc::vec` implementation changes and iterator specialization. It complements correctness files under `tests/vec.rs`, which are outside this work item.

## Risks
Unsafe `vec_cast` uses `transmute_copy` and is suitable only for controlled benchmark types. Some benches deliberately compare optimized and reference patterns, so changes to setup can invalidate comparisons. Large sizes can stress memory on constrained targets, with special handling for emscripten.

## Test/Build Signals
Libtest benchmark timings and configured `b.bytes` values provide throughput signals. Requires nightly `test` and in-place iteration features. Slowdowns in allocation reuse, trusted-length extension, dedup, or retain are the main regression indicators.
