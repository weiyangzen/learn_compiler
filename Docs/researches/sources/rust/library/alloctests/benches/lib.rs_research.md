# Research: sources/rust/library/alloctests/benches/lib.rs

## Purpose

`benches/lib.rs` is the root of the `allocbenches` target. It enables nightly benchmark features, excludes Miri, imports benchmark modules, and provides a deterministic RNG helper shared by benchmarks.

## Important APIs/Data Structures

- Crate attributes enable internal/nightly features: `iter_next_chunk`, `repr_simd`, `slice_partition_dedup`, `strict_provenance_lints`, and `test`.
- `#![cfg(not(miri))]` prevents the bench target from running under Miri.
- `extern crate test` enables `#[bench]` and `test::Bencher`.
- Modules include `binary_heap`, `btree`, `linked_list`, `slice`, `str`, `string`, `vec`, and `vec_deque`.
- `bench_rng()` returns a `rand_xorshift::XorShiftRng` seeded with a fixed 16-byte seed.

## Control Flow

At compile time the file loads each benchmark module. At runtime each benchmark independently calls shared helpers as needed. `bench_rng` constructs a new deterministic RNG per caller, ensuring repeatable benchmark input across runs.

## Dependencies

The file depends on the unstable `test` crate, `rand::SeedableRng`, `rand_xorshift`, and all sibling benchmark modules.

## Integration Points

`Cargo.toml` registers this file as the `allocbenches` bench target with `test = true`. It is the common entry point for allocation-library collection, slice, string, and vector benchmarks.

## Risks

Feature gates and internal features tie this target to the Rust nightly/compiler build environment. Adding a benchmark module requires a `mod` declaration here. The fixed RNG seed improves reproducibility but may not represent every workload distribution.

## Test/Build Signals

Signals include successful compilation of `allocbenches`, no Miri execution for this slow target, and benchmark modules being discoverable through the test benchmark harness. Deterministic data generation is a consistency signal for comparing runs.
