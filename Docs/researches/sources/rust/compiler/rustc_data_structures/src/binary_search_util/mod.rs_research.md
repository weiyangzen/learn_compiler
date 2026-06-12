# Research: sources/rust/compiler/rustc_data_structures/src/binary_search_util/mod.rs

## Purpose

`binary_search_util/mod.rs` provides a helper for treating a sorted slice as a multi-map and retrieving all entries matching a key.

## Important APIs/Data Structures

- `binary_search_slice<'d, E, K>` accepts a data slice, key extraction closure, and target key.
- It returns the subslice containing all matching entries or an empty slice.
- The key type must implement `Ord`.

## Control Flow

The function finds the first element with key not less than the target via `partition_point`. If that point is at the end or not equal, it returns `&[]`. Otherwise it searches from the following element for the first key greater than the target and returns the range from `start` to `end`.

## Dependencies

It depends only on slice `partition_point`, `Ord`, and the caller's sorted-data invariant. Tests are included through the sibling `tests` module.

## Integration Points

It is a small shared utility for data structures that store dense sorted `(key, value)` arrays instead of hash maps when multiple entries can share a key.

## Risks

Correctness requires the slice be sorted by the same `key_fn`; the function does not verify that invariant. `key_fn` is called repeatedly, so expensive extractors can affect performance.

## Test/Build Signals

Signals are the included unit tests for present, missing, and duplicate keys. Additional coverage would test empty slices and boundary keys.
