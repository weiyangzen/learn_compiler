# Research: sources/rust/compiler/rustc_data_structures/src/flat_map_in_place.rs

## Purpose

`flat_map_in_place.rs` implements an unsafe-but-contained in-place flat-map operation for vector-like containers, allowing each input element to expand to zero or more output elements without allocating a second vector.

## Important APIs/Data Structures

- `FlatMapInPlace<T>` exposes `flat_map_in_place` over `FnMut(T) -> I` where `I: IntoIterator<Item = T>`.
- Unsafe trait `FlatMapInPlaceVec` abstracts vector operations needed by the algorithm.
- The blanket impl covers any vector-like type implementing `FlatMapInPlaceVec`.
- The algorithm uses raw reads/writes, explicit length manipulation, and panic cleanup guards.

## Control Flow

The implementation tracks a read position, write position, and original length. It moves each old element out, calls the mapping function, writes produced elements into earlier free slots when possible, and appends when expansion exceeds reclaimed capacity. Drop guards preserve initialized elements and prevent double-drops if the mapper or iterator panics.

## Dependencies

It depends on standard pointer operations and whatever vector type implements the unsafe `FlatMapInPlaceVec` contract. The contract requires correct `as_mut_ptr`, `len`, `set_len`, `push`, and capacity/initialization behavior.

## Integration Points

It provides a reusable transformation primitive for compiler data structures that need efficient filter-map/flat-map behavior in place.

## Risks

The unsafe trait is the main risk: an incorrect implementor can cause memory unsafety. Panic paths are delicate because both unread original elements and newly written outputs must be dropped exactly once. The algorithm assumes mapper output items have the same type as input elements.

## Test/Build Signals

Signals should include unit tests for shrinking, same-size mapping, expansion, empty output, and mapper/iterator panic behavior. Build signals catch trait contract API changes, but memory correctness needs Miri or sanitizer-style testing.
