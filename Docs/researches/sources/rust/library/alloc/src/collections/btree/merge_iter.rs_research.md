# Research: sources/rust/library/alloc/src/collections/btree/merge_iter.rs

## Purpose

This file implements `MergeIterInner`, a small reusable core for merging two strictly ascending iterators. It is suitable for B-tree set/map operations such as union-like and symmetric-difference-like traversals where each step may yield an item from the left source, the right source, or matching items from both.

## Important APIs/Data Structures

- `MergeIterInner<I: Iterator>` stores iterator `a`, iterator `b`, and an optional one-item lookahead `peeked`.
- Private enum `Peeked<I>` stores a deferred item from either iterator as `A(I::Item)` or `B(I::Item)`.
- `MergeIterInner::new(a, b)` constructs the merge core.
- `MergeIterInner::nexts(cmp)` returns `(Option<I::Item>, Option<I::Item>)`, where two `Some` values indicate equal items under the comparator, and a single `Some` indicates an item unique to one side or non-strict input ordering.
- `MergeIterInner::lens()` returns upper-bound lengths for the two sources, including any peeked item.
- `Clone` and `Debug` implementations forward to the wrapped iterators, items, and lookahead.

## Control Flow

`nexts` first consumes any saved lookahead. If a saved left item exists, it pairs it with the next item from `b`; if a saved right item exists, it pairs it with the next item from `a`; otherwise it pulls one item from each iterator. When both sides produce an item, it compares them. If the left item is less, the right item is saved as lookahead and the left item is returned alone. If the right item is less, the left item is saved and the right item is returned alone. If they compare equal, both are returned together and no lookahead is saved.

The method requires `I: FusedIterator`, so once a source is exhausted it can keep being polled safely without later producing more items. `lens` adjusts `ExactSizeIterator::len` results by adding one to the side with a saved lookahead.

## Dependencies

- Uses `core::cmp::Ordering` for comparator outcomes.
- Uses `core::fmt::{self, Debug}` for diagnostics.
- Uses `core::iter::FusedIterator` to simplify exhaustion behavior.

## Integration Points

- The file is declared by `collections/btree/mod.rs` as `mod merge_iter`.
- It is a shared internal utility for B-tree operations that merge sorted streams. In the wider btree module, set operations are the most likely direct consumers, while map append/merge in the listed `map.rs` uses cursor-based merging rather than this helper.
- Comparator injection keeps the helper independent of concrete key/value item shape.

## Risks

- Correctness depends on both input iterators being strictly ascending according to the provided comparator. Non-strict or inconsistent ordering can produce single-sided outputs for items that conceptually should have matched.
- Only one item of lookahead is stored; this matches two-way merge assumptions but does not repair badly ordered inputs.
- `lens` returns per-side upper bounds, not necessarily the final merged iterator length, and downstream code must interpret it correctly.
- If a consumer passes a comparator inconsistent with the iterator ordering, duplicate handling and equality pairing will be wrong.

## Test/Build Signals

- No tests are defined in this file.
- Indirect coverage is expected through B-tree set/map tests that exercise operations built on `MergeIterInner`.
- Compile-time signals include `Clone`/`Debug` bounds and the `FusedIterator`/`ExactSizeIterator` method constraints.
- No build was run as part of this research pass; conclusions are based on the listed source files only.
