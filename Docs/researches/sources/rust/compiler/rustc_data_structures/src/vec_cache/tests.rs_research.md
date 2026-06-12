# Research: sources/rust/compiler/rustc_data_structures/src/vec_cache/tests.rs

## Purpose

This module tests bucket indexing and core `VecCache` insertion/lookup behavior, including sparse and concurrent writes.

## Important APIs/Data Structures

Tests use `BucketIndex::{from_raw, to_usize, iter_all, enumerate_buckets, capacity}`, `SlotIndex::from_index`, `ENTRIES_BY_BUCKET`, and `VecCache::{default, complete, lookup}`.

## Control Flow

Bucket tests check range panics, round trips, iterator lengths, total capacity of `2^32`, and the static entries table. Cache tests verify empty lookups, simple insert and lookup, sparse power-of-two keys that force bucket allocation, and concurrent distinct-key inserts from scoped threads. Exhaustive tests over all `u32` keys are disabled under Miri.

## Dependencies

The module imports `super::*`, uses the standard test harness, and uses `std::thread::scope` for concurrency stress.

## Integration Points

These tests are included by `vec_cache.rs` and directly validate the key-to-bucket mapping that the query cache relies on for memory safety and coverage of the entire `u32` key domain.

## Risks

The exhaustive tests are expensive and gated out for Miri. The concurrency test writes distinct keys only, so it does not cover the documented panic path for racing writes to the same key. Sparse allocation behavior differs by platform to avoid excessive resident memory.

## Test/Build Signals

Passing tests signal that bucket math, lazy allocation, present-key tracking for inserted keys, and basic concurrent population remain sound for tested cases.
