# Research: sources/rust/compiler/rustc_data_structures/src/binary_search_util/tests.rs

## Purpose

`binary_search_util/tests.rs` unit-tests the sorted-slice multi-map helper.

## Important APIs/Data Structures

- `Element` is `(usize, &'static str)`.
- `test_map` creates unsorted duplicate-key data and sorts it with `get_key`.
- `binary_search_slice_test` checks hits, misses, and duplicate-key ranges.

## Control Flow

The test builds the map, then queries keys `0`, `1`, `3`, `22`, and `23`. It expects single-entry ranges for keys `0` and `22`, an empty slice for missing keys, and the two sorted duplicate entries for key `3`.

## Dependencies

The test depends on `super::*`, standard `Vec::sort_by_key`, and the local `binary_search_slice` function.

## Integration Points

It is wired through `#[cfg(test)] mod tests` in `binary_search_util/mod.rs`.

## Risks

The test relies on sort stability preserving `three-a` before `three-b`; `Vec::sort_by_key` is stable in Rust. It does not cover empty data or duplicate groups at the beginning/end beyond the current examples.

## Test/Build Signals

`cargo test -p rustc_data_structures binary_search_slice_test` should pass and confirms the helper's start/end partition logic.
