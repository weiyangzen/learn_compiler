# Research: sources/rust/library/alloc/src/vec/mod.rs

## Purpose

`vec/mod.rs` is the primary implementation and public documentation for `alloc::vec::Vec`. It defines the growable contiguous array type, wires in all vector submodules, exposes stable and unstable APIs, and implements allocation, raw-parts conversion, mutation, iteration, trait integration, and drop behavior.

## Important APIs/Data Structures

- `Vec<T, A = Global>` stores `buf: RawVec<T, A>` and `len: usize`.
- Constructors and raw-parts APIs include `new`, `with_capacity`, `try_with_capacity`, `new_in`, `with_capacity_in`, `from_raw_parts`, `from_parts`, allocator-aware variants, `into_raw_parts`, and `into_parts`.
- Capacity APIs include `capacity`, `reserve`, `reserve_exact`, `try_reserve`, `try_reserve_exact`, `shrink_to_fit`, `shrink_to`, and fallible shrink variants.
- Element APIs include `push`, `push_mut`, `push_within_capacity`, `pop`, `pop_if`, `peek_mut`, `insert`, `insert_mut`, `remove`, `try_remove`, `swap_remove`, `append`, `drain`, `splice`, `extract_if`, `clear`, and `truncate`.
- Slice/raw access APIs include `as_slice`, `as_mut_slice`, `as_ptr`, `as_mut_ptr`, `as_non_null`, `spare_capacity_mut`, `split_at_spare_mut`, `set_len`, and `leak`.
- Conversion and shape APIs include `into_boxed_slice`, `into_array`, `split_off`, `resize`, `resize_with`, `extend_from_slice`, `extend_from_within`, `into_chunks`, `into_flattened`, and unstable `recycle`.
- Trait impls cover deref/indexing, clone, hash, ordering, `FromIterator`, `IntoIterator`, `Extend`, `Drop`, default/debug/as-ref/as-mut, slice/array/Cow/Box/string conversions, and `TryFrom<Vec<T, A>> for [T; N]`.

## Control Flow

Construction delegates allocation to `RawVec` and initializes `len` to zero. Push-like APIs grow the buffer when `len == capacity`, write the new element with raw pointer operations, then advance `len`. Removal APIs read or drop the target element, shift tail elements when order must be preserved, and reduce `len`. Retain and dedup paths use panic guards to keep the vector contiguous and length-correct if user predicates or destructors panic.

Raw-parts APIs transfer ownership by wrapping `self` in `ManuallyDrop`, exposing the pointer, length, capacity, and optionally allocator. Reconstitution validates `length <= capacity` through UB precondition checks and creates `RawVec` from the supplied allocation. Extension and collection flow through specialization modules such as `spec_extend`, `spec_from_iter`, and `spec_from_elem`. Drop converts initialized elements to a mutable slice and drops them in place, leaving deallocation to `RawVec`.

## Dependencies

The file depends on `RawVec`, allocator traits and errors, `Box`, `Cow`, iterator traits, pointer/memory primitives, slice indexing/range helpers, hashing/formatting/ordering traits, `MaybeUninit`, `ManuallyDrop`, and unstable compiler intrinsics/attributes for const allocation, UB checks, specialization, and transmutability. It imports sibling modules for drain, extraction, into-iter, partial equality, splicing, specialization, and panic/drop helpers.

## Integration Points

`Vec` is a central `alloc` type and backs `vec!`, `String`, boxed slices, collection conversions, iterator collection, and many standard-library APIs. This file re-exports `Drain`, `IntoIter`, `Splice`, `ExtractIf`, and `PeekMut`, and it is the hub that connects `RawVec` allocation policy with safe collection methods. Allocator-parameterized APIs integrate with the unstable `allocator_api`.

## Risks

Most behavioral risk is in unsafe length, pointer, and allocation invariants: initialized elements must always occupy `0..len`, `len <= capacity`, allocations must use matching layout and allocator, and zero-sized types must respect the `usize::MAX` capacity convention. Panic guards in `retain`, `dedup_by`, and extension paths are critical for avoiding leaks and double drops. Raw pointer access APIs intentionally avoid materializing references, so aliasing guarantees must remain accurate. Any specialization change can affect performance, capacity behavior, or drop order.

## Test/Build Signals

Signals include the Rust `alloc` and `alloctests` vector suites, Miri runs for unsafe pointer/drop behavior, doctests for public examples, allocator API tests, panic-safety/drop-count tests for retain/dedup/extend/drain/splice, and benchmarks for push, extend, collect, and slice conversion paths. Build coverage should include `no_global_oom_handling`, custom allocators, zero-sized types, const-enabled APIs, and unstable feature gates used by new methods.
