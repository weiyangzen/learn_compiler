# Research: sources/rust/library/alloc/src/vec/extract_if.rs

## Purpose

`vec/extract_if.rs` implements `Vec::extract_if`, a lazy iterator that visits a range of a vector, passes each element by mutable reference to a predicate, removes elements whose predicate returns true, and yields removed elements.

## Important APIs/Data Structures

- `ExtractIf<'a, T, F, A>` holds a mutable reference to the vector, current index `idx`, exclusive range end `end`, deletion count `del`, original length `old_len`, and predicate `pred`.
- `new` computes the concrete range with `slice::range`, records the original length, and temporarily sets vector length to zero.
- `Iterator<Item = T>` is implemented for predicates `F: FnMut(&mut T) -> bool`.
- `Drop` backshifts trailing elements and restores the vector length.
- `Debug` reports retained elements, remaining range, and skipped tail using raw slices because vector length is temporarily zero.

## Control Flow

Construction records the original vector length and sets `vec.len()` to zero as a leak-amplification guard. During iteration, `next` walks from `idx` to `end`. It gets the current element through raw pointer arithmetic because safe indexing would see length zero. The predicate runs before `idx` advances, so a panicking predicate does not leak the current element. If the predicate returns true, the element is read out and yielded; otherwise, if prior deletions created holes, the retained element is copied backward into the earliest hole.

When the iterator is dropped, any untouched tail from `idx..old_len` is copied backward by `del` slots if deletions occurred, then the vector length is restored to `old_len - del`.

## Dependencies

- `super::Vec` supplies raw buffer access and allocator access.
- `crate::alloc::{Allocator, Global}` supports allocator-parameterized vectors.
- `core::{ptr, slice, fmt}` and `core::ops::{Range, RangeBounds}` provide pointer moves, range normalization, and formatting.

## Integration Points

- Constructed by `Vec::extract_if` and intended to share behavior with `retain_mut`-style filtering while yielding removed elements.
- The source vector remains borrowed mutably for the iterator lifetime, preventing outside mutation while the internal length is temporarily zero.
- `allocator` mirrors other vector iterators' unstable allocator API access.

## Risks

- Setting vector length to zero protects against leaks if the iterator is forgotten, but it requires every access and debug view to use raw pointers and maintain explicit invariants.
- Predicate panics must leave the current element accounted for; advancing `idx` before predicate execution would be unsound.
- Backward copying must use the right copy primitive and ranges because removed holes and retained elements may be adjacent.
- Forgetting the iterator intentionally leaks all elements because the vector length remains zero; this is the tradeoff chosen to avoid double-drop/leak amplification of arbitrary unvisited state.

## Test/Build Signals

- The file has a doctest for basic creation and a `must_use` message warning that the iterator is lazy.
- No local tests are present.
- Important tests should cover partial consumption, dropped iterators, panicking predicates, empty ranges, skipped tails outside the range, all-remove/no-remove cases, and debug formatting while iteration is in progress.
