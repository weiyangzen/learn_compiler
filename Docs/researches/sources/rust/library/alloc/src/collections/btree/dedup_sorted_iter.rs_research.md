# Research: sources/rust/library/alloc/src/collections/btree/dedup_sorted_iter.rs

## Purpose

This file defines `DedupSortedIter`, an adapter for sorted `(K, V)` iterators that suppresses duplicate keys and yields only the last key-value pair for each run of equal keys. It is intended for BTree bulk building from sorted input.

## Important APIs/data structures

- `DedupSortedIter<K, V, I>` wraps `Peekable<I>`.
- `new(iter: I)` stores `iter.peekable()`.
- `Iterator for DedupSortedIter` requires `K: Eq` and `I: Iterator<Item = (K, V)>`.
- `next` returns `Option<(K, V)>`, preserving owned keys and values from the source iterator.

## Control flow

`next` loops until it finds a candidate whose key differs from the next peeked key. It consumes one item, peeks at the following item, and returns the consumed item if there is no following item or the keys differ. If the next key is equal, it discards the current item and continues, so the last item in an equal-key run is the one yielded.

## Dependencies

The implementation depends only on `core::iter::Peekable`. The doc comment names `BTreeMap::bulk_build_from_sorted_iter` as the intended consumer.

## Integration points

Bulk BTree construction can use this adapter to handle sorted input with duplicate keys before inserting into tree nodes. It avoids building duplicate entries while preserving the final value for each key, matching map overwrite semantics for sorted duplicate runs.

## Risks

The adapter assumes equal keys are contiguous, which is only true for sorted input. If unsorted input is passed, non-contiguous duplicates will not be deduplicated. It uses `Eq` rather than `Ord`, relying on upstream sorting rather than performing comparisons itself. Dropped duplicate values are discarded immediately as iteration advances.

## Test/build signals

Useful tests should cover empty input, single input, no duplicates, duplicate runs at beginning/middle/end, all duplicates, and unsorted input behavior as a documented non-guarantee. The key build signal is that the adapter remains allocation-free and generic over any iterator of owned `(K, V)` pairs.
