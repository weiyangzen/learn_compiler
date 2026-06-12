# Research: sources/rust/library/alloc/src/collections/btree/map/tests.rs

## Purpose

This file is the comprehensive unit test suite for `BTreeMap` in `map.rs` and its entry/cursor behavior. It validates public API behavior, internal structural invariants, sorted ordering, panic/drop safety, unusual key orderings, allocator-sensitive tree height paths, and unstable feature paths such as merge, extract-if, try-insert, and cursors. The tests live inside `map.rs`'s `#[cfg(test)] mod tests`, giving them access to private internals.

## Important APIs/Data Structures

- Test helper constants `MIN_INSERTS_HEIGHT_1` and `MIN_INSERTS_HEIGHT_2` select sizes that force one-level and two-level internal roots.
- `test_all_refs` collects mutable references from iterators and swaps through them to expose aliasing problems under Miri.
- Private test-only impls on `BTreeMap` add `check_invariants`, `check`, `height`, `dump_keys`, `assert_strictly_ascending`, and `compact`.
- Private test-only impl on `NodeRef<Immut, _, _, LeafOrInternal>` adds recursive `assert_min_len`.
- The `test_extract_if` nested module groups many range-removal and panic-safety cases.
- Macros `create_append_test` and `create_merge_test` generate size-varied append/merge tests.
- External test fixtures include `CrashTestDummy`, `Panic`, `Governed`, `Governor`, `Cyclic3`, `IdBased`, and `DeterministicRng`.

## Control Flow

The suite starts by defining invariant checks. `check_invariants` verifies root parent pointers, computed length, minimum node length, and iterator coverage. `check` adds strict ascending-key validation under the current `Ord` implementation. Most mutating tests call one of these helpers after operations to catch structural corruption immediately.

Basic behavior tests exercise insertion, replacement, removal, indexing, iteration, reverse iteration, range iteration, range mutation, borrowed-key lookup, entry operations, first/last APIs, `pop_first`/`pop_last`, zero-sized keys/values, clearing, cloning, extending by references, array conversion, and key/value owning iterators.

Range tests check small, height-one, large, inclusive maximum, equal-empty, and borrowed-key cases. Panic tests verify invalid range bounds produce expected panics. Additional tests intentionally alter ordering through `ord_chaos` helpers to distinguish pure structural invariants from sorted-key assumptions.

`test_extract_if` runs removal/retention cases across empty, underfull, leaf-only, height-one, and height-two maps. It also checks mutation through the predicate and panic behavior when either element drop or predicate query panics.

Append and merge macro tests build overlapping maps at many sizes, including sizes chosen to exercise right-edge repair, underfull leaves, empty nodes after root-level insertion, and multi-level trees. Extra panic tests use `CrashTestDummy` to inspect drop counts when duplicate keys or merge conflict closures panic.

Split-off tests use deterministic random data and carefully chosen split keys to verify empty-left, empty-right, tiny-side, halfway, and large sorted cases. Cursor tests verify lower/upper bound placement, next/prev/peek behavior, mutable insertion/removal, mutable-key cursor behavior, empty-map insertion, and errors for out-of-order cursor insertions.

## Dependencies

- Imports `super::*`, giving access to `BTreeMap`, iterator types, node internals, and private constants from `map.rs`.
- Uses `std::ops::Bound`, `std::panic::{catch_unwind, AssertUnwindSafe}`, `AtomicUsize`, `cmp`, and `iter`.
- Uses alloc crate types `Box`, `Rc`, `String`, `Vec`, and `Debug`.
- Uses repository test helpers for deterministic randomness, crash/drop accounting, and adversarial ordering.

## Integration Points

- Directly tests private tree state through `Root`, `NodeRef`, `Handle`, node marker types, and `node::CAPACITY`.
- Validates behavior from `map.rs` and `map/entry.rs` together; for example `insert` delegates to `entry`, and removal through entries shares lower-level removal logic.
- Exercises lower-level modules indirectly through public operations: insertion/splitting, deletion/fixing, range navigation, cursor navigation, bulk construction, and owning deallocation.
- Miri-specific conditionals reduce test sizes where full stress loops would be too slow, while preserving targeted coverage.

## Risks

- Because tests access private internals, changes in internal node layout or height behavior can require updating test helper thresholds even when public behavior remains correct.
- `MIN_INSERTS_HEIGHT_2` is explicitly tied to `node::CAPACITY` and insertion choices; if those change, several height-sensitive tests may lose coverage or fail.
- Panic/drop tests depend on exact drop-count expectations. Comments note known Rust issue behavior in merge conflict panic paths, so maintenance must distinguish intended leaks from currently accepted behavior.
- Some tests with adversarial `Ord` implementations validate containment of logic errors, not normal sorted-map semantics. They should not be interpreted as defining deterministic results for invalid ordering.
- Long stress tests such as intertwined insert/remove use large loop counts outside Miri and may be expensive in constrained environments.

## Test/Build Signals

- Test names cover levels, basic large/small operations, iteration variants, range variants, retain, extract-if, borrow, entry, extend-ref, zero-sized types, clear, clone, type variance/Send/Sync, first/last APIs, try-insert, append, merge, split-off, owning iterator drop safety, cursors, and identity-based key preservation.
- Several tests are ignored when panic unwinding is unavailable via `#[cfg_attr(not(panic = "unwind"), ignore = "test requires unwinding support")]`.
- Some large append/merge tests are skipped under Miri via `#[cfg(not(miri))]`.
- No build was run as part of this research pass; conclusions are based on the listed source files only.
