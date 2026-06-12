# Research: sources/rust/library/alloctests/benches/btree/map.rs

## Purpose

`btree/map.rs` defines the `BTreeMap` portion of allocation benchmarks. It measures insertion, collection, lookup, iteration, range creation, first/last access, cloning, clearing, draining, popping, and removal patterns.

## Important APIs/Data Structures

- Macro families generate repeated benches: `map_insert_rand_bench`, `map_insert_seq_bench`, `map_from_iter_rand_bench`, `map_from_iter_seq_bench`, `map_find_rand_bench`, and `map_find_seq_bench`.
- Helper functions include `bench_iteration`, `bench_iteration_mut`, `bench_first_and_last_nightly`, `bench_first_and_last_stable`, `bench_range`, `bench_iter`, `slim_map`, and `fat_val_map`.
- Constants `BENCH_RANGE_SIZE`, `BENCH_RANGE_COUNT`, and `FAT` parameterize range and large-value benchmarks.
- Public `#[bench]` functions cover sizes from empty maps to one million entries for selected iteration cases.

## Control Flow

Generated insert benches prepopulate a map, then repeatedly insert and remove one key. Collection benches build maps from prebuilt vectors. Find benches prepopulate maps and cycle through shuffled or sequential keys. Range benches repeatedly create range iterators over many bounds. Clone benches clone maps and immediately perform a follow-up operation such as clear, extract, into-iter, pop, or remove.

## Dependencies

The file uses `std::collections::BTreeMap`, `std::ops::RangeBounds`, `rand::{Rng, distr::Uniform, seq::SliceRandom}`, `test::{Bencher, black_box}`, and the deterministic `crate::bench_rng()`.

## Integration Points

`btree/mod.rs` includes this module, and `benches/lib.rs` includes `btree`. It benchmarks the standard library's allocation-backed B-tree map implementation.

## Risks

Large cases such as `iter_1m` can be memory-intensive and are ignored on Emscripten. Randomized benches depend on deterministic RNG seeding for reproducibility. Some benchmarks measure iterator construction rather than full consumption, so interpretation must match the specific operation.

## Test/Build Signals

Signals include successful nightly bench compilation, deterministic benchmark setup, and no assertion failures in clone-and-drain or clone-and-remove cases. Performance changes across generated benchmark families are the main regression signal.
