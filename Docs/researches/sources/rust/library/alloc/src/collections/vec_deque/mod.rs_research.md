# Research: sources/rust/library/alloc/src/collections/vec_deque/mod.rs

## Purpose

This file is the primary `alloc::collections::vec_deque` implementation. It defines `VecDeque<T, A>`, a growable double-ended queue backed by a circular `RawVec`, and exposes the stable deque API: construction, indexing, reservation, slicing, iteration, draining, insertion/removal at both ends and interior positions, rotation, contiguity repair, search, retention, cloning, and conversions to and from `Vec` and arrays.

## Important APIs/Data Structures

- `VecDeque<T, A = Global>` stores `head: WrappedIndex`, `len: usize`, and `buf: RawVec<T, A>`. Logical index `0` lives at `buf[head]`; logical contents may wrap around the allocation.
- `WrappedIndex` is an internal transparent wrapper over `usize` that separates buffer offsets from logical indices and centralizes wrapping assumptions.
- Public constructors include `new`, `with_capacity`, `try_with_capacity`, `new_in`, and `with_capacity_in`.
- Capacity APIs include `capacity`, `reserve`, `reserve_exact`, `try_reserve`, `try_reserve_exact`, `shrink_to_fit`, and `shrink_to`.
- Access APIs include `get`, `get_mut`, indexing traits, `front`, `front_mut`, `back`, `back_mut`, `as_slices`, `as_mut_slices`, `range`, and `range_mut`.
- Mutation APIs include `push_front`, `push_front_mut`, `push_back`, `push_back_mut`, `pop_front`, `pop_back`, `pop_front_if`, `pop_back_if`, `insert`, `insert_mut`, `remove`, `swap_remove_front`, `swap_remove_back`, `split_off`, `append`, `truncate`, `truncate_front`, `clear`, `retain`, `retain_mut`, `resize`, `resize_with`, `extend_from_within`, and `prepend_from_within`.
- Re-exported iterator and drain types are `Drain`, `ExtractIf`, `Iter`, `IterMut`, `IntoIter`, and, when allocation/OOM support is present, unstable `Splice`.
- Trait impls cover `Clone`, `Drop`, `Default`, equality/order/hash, indexing, `FromIterator`, `IntoIterator`, `Extend`, `Debug`, `From<Vec>`, `From<VecDeque> for Vec`, and `From<[T; N]>`.

## Control Flow

Core deque operations translate logical indices with `to_wrapped_index`, `wrap_add`, and `wrap_sub`, then use raw pointer helpers (`buffer_read`, `buffer_write`, `copy`, `copy_nonoverlapping`, `wrap_copy`, `copy_slice`, `write_iter_wrapping`) to operate across one or two physical ranges. Push operations grow when full and write at the wrapped front or back; pop operations adjust `head`/`len` before reading the removed slot. Interior insert/remove chooses the shorter side to shift so movement is bounded by the nearer end.

Capacity growth flows through `RawVec` and then `handle_capacity_increase`, which repairs the physical ring layout after the backing allocation changes size. Shrinking and `make_contiguous` have several cases depending on free space and which wrapped segment is shorter; the general contiguity path first moves one wrapped segment next to the other and then rotates a slice.

Iterators and ranges derive from `as_slices`/`as_mut_slices`, so wrapped storage becomes one or two slice ranges. `binary_search_by` and `partition_point` are aware of those two slices and decide whether to search the back slice or front slice by probing the first back element. `FromIterator` delegates to `SpecFromIter`, and `Extend` delegates to `SpecExtend`, both defined in sibling files.

## Dependencies

This module depends heavily on `core` pointer, slice, range, hash, ordering, formatting, and iterator traits, plus `alloc` internals: `Allocator`, `Global`, `RawVec`, `Vec`, `TryReserveError`, and `TryReserveErrorKind`. It imports local modules for drain/extract/iteration/splice/specialized extend/from-iter behavior. Some APIs are gated by `not(no_global_oom_handling)`, unstable feature flags such as `deque_extend_front`, allocator API gates, and diagnostic/stability attributes.

## Integration Points

`VecDeque` is the public collection type exported through `alloc`/`std::collections`. Sibling modules implement iterator and drain machinery against this file's private fields and helper methods. `spec_extend.rs` and `spec_from_iter.rs` plug into `Extend` and `FromIterator`, while `splice.rs` plugs into the unstable `splice` method by using private `Drain` operations. Conversions with `Vec` share allocation ownership through raw parts, so layout invariants in both collection types must stay aligned.

## Risks

The main risk is unsafe memory movement around a wrapped buffer. Incorrect `head`, `len`, capacity, or wrapped-index arithmetic can read uninitialized memory, overwrite live elements, double-drop, leak elements on panic, or break allocator ownership during `Vec` conversion. ZST handling has separate overflow and capacity semantics. Panic safety is delicate in `Drop`, `append`, clone-from-within paths, `drain`/`splice`, and any path that updates `len` incrementally. Hash/equality must not depend on the arbitrary split returned by `as_slices`.

## Test/Build Signals

The adjacent `tests.rs` file exercises broad `VecDeque` behavior: insertion/removal under many head positions, reserve/try-reserve overflow behavior, ranges, drain, shrink, split, conversions, extend with `TrustedLen`, contiguity repair, retention/drop behavior, hash equivalence across different physical layouts, extract-if panic safety, and benchmarks for push/pop/retain. Doctests in this file document public examples for most APIs. Feature-gated and allocator-gated paths need builds under matching configurations to cover unstable `deque_extend_front`, allocator API, and `no_global_oom_handling` conditionals.
