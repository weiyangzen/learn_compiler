# Research: sources/rust/library/core/src/slice/index.rs

## Purpose
This file implements indexing for `[T]`: the public `Index`/`IndexMut` bridge, the unsafe sealed `SliceIndex` trait, concrete index/range implementations, panic diagnostics, unchecked pointer helpers, and utility functions that convert `RangeBounds` into validated slice ranges.

## Important APIs/data structures
- `impl<T, I> Index<I> for [T]` and `IndexMut<I> for [T]` delegate to `I: SliceIndex<[T]>`.
- `private_slice_index::Sealed` restricts `SliceIndex` implementors to standard index forms and selected internal wrappers.
- `pub const unsafe trait SliceIndex<T: ?Sized>` defines associated `Output` and methods `get`, `get_mut`, unsafe `get_unchecked`, unsafe `get_unchecked_mut`, `index`, and `index_mut`.
- Implemented index forms include `usize`, `ops::IndexRange`, `ops::Range<usize>`, `ops::RangeTo<usize>`, `ops::RangeFrom<usize>`, `ops::RangeFull`, `ops::RangeInclusive<usize>`, `ops::RangeToInclusive<usize>`, `(ops::Bound<usize>, ops::Bound<usize>)`, and new `crate::range::*` wrappers.
- `slice_index_fail` provides cold tracked panic paths with specific messages for start out of range, end out of range, and start greater than end.
- `get_offset_len_noubcheck` and `get_offset_len_mut_noubcheck` build raw slice pointers after callers have already checked bounds.
- Public unstable helpers `range` and `try_range` validate arbitrary `RangeBounds` against a `..len` bound.
- Internal helpers `into_range_unchecked`, `try_into_slice_range`, and `into_slice_range` convert bound pairs to concrete `start..end` ranges.

## Control flow
Safe indexing delegates through `SliceIndex::index`/`index_mut`, which either returns a reference or calls `slice_index_fail`. Fallible access through `get`/`get_mut` performs the same range validation but returns `None` instead of panicking. Unchecked access methods assert unsafe preconditions for UB checking and then construct raw element or subslice pointers directly.

`usize` indexing checks `self < slice.len()` for fallible access and uses intrinsic indexing for panicking access. Range indexing validates both ordering and end bounds, commonly through `checked_sub(end, start)` to prove nonnegative length and expose unchecked subtraction to MIR/codegen. `IndexRange` is simpler because the type itself guarantees `start <= end`.

Range aliases are mostly normalized into existing `ops` ranges. `RangeTo` maps to `0..end`, `RangeFrom` maps to `start..slice.len()`, `RangeFull` returns the entire slice, and inclusive ranges add one to the end after proving it is strictly below `len`. New `crate::range` API types convert into their `ops` equivalents.

`range` and `try_range` read `start_bound` and `end_bound`, then `into_slice_range` or `try_into_slice_range` handles inclusive/exclusive/unbounded conversion while detecting overflow and out-of-bounds cases. Bound-pair indexing reuses the same conversion helpers, with unchecked variants using `into_range_unchecked`.

## Dependencies
- Uses `crate::intrinsics::slice_get_unchecked`, `offset`, `aggregate_raw_ptr`, `unchecked_sub`, and `assume` for low-level pointer and optimization behavior.
- Uses `crate::panic::const_panic` for const-compatible diagnostic panics.
- Uses `crate::ub_checks::assert_unsafe_precondition` to validate unsafe caller obligations in checked UB modes.
- Uses `crate::{ops, range}` for standard and new range types, bounds, and `RangeBounds`.
- Uses `crate::marker::Destruct` for const generic range conversion bounds.

## Integration points
- This is the backend for all slice indexing syntax, `slice[index]`, `slice[range]`, `get`, `get_mut`, and unchecked access forms.
- `SliceIndex` is a diagnostic item with custom `rustc_on_unimplemented` messages, including special guidance for string indexing errors.
- The new `crate::range` wrapper implementations integrate newer range API types with legacy `ops` range indexing.
- The `range`/`try_range` helpers provide reusable range validation for callers that need a concrete range safe to pass to unchecked slice operations.
- Internal `Last` and `Clamp<T>` sealed implementors show pending integration with experimental index wrapper APIs.

## Risks
- Unsafe methods are UB if called with out-of-bounds indexes or dangling slice pointers even when the returned pointer is unused.
- Pointer construction helpers intentionally omit extra UB checks for performance; all callers must uphold prior validation exactly.
- Inclusive ranges must reject `end == len` before adding one; this is a common overflow/out-of-bounds edge.
- `RangeFrom` and unchecked range paths use slice length from raw slice pointers, so dangling or invalid metadata would break safety assumptions.
- Panic messages and their branch ordering are user-visible and compiler-test visible.
- The file uses const unstable APIs and low-level intrinsics; small rewrites can affect const indexing or generated MIR/codegen.

## Test/build signals
- `#[rustc_const_unstable(feature = "const_index")]` and `const_range` annotations indicate const-indexing compiletests are important.
- Expected tests should cover all index forms, empty slices, boundary ranges, inverted ranges, inclusive `usize::MAX`, `get` versus panicking indexing, and `try_range` `None` behavior.
- UB-check assertions imply Miri or UB-check test coverage for invalid `get_unchecked` callers.
- No inline tests are present; coverage is expected through slice indexing tests, compiler diagnostics tests for `SliceIndex`, const-eval tests, and unsafe-code validation.
