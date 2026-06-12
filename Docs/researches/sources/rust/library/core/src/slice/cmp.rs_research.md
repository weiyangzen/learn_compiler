# Research: sources/rust/library/core/src/slice/cmp.rs

## Purpose
This file implements comparison behavior for `[T]`: equality, partial ordering, total ordering, and optimized `contains` support. It combines generic element-by-element logic with specialization hooks for bytewise equality, unsigned-byte lexicographic ordering, and fast search paths.

## Important APIs/data structures
- `impl<T, U> const PartialEq<[U]> for [T]` compares length first, then delegates equal-length comparison to `SlicePartialEq::equal_same_length`.
- `impl<T: Eq> Eq for [T]`, `impl<T: Ord> Ord for [T]`, and `impl<T: PartialOrd> PartialOrd for [T]` provide lexicographic slice comparison.
- Hidden specialization traits `SlicePartialEq<B>`, `SlicePartialOrd`, `SliceChain`, and `SliceOrd` separate public trait impls from optimized internal implementations.
- `AlwaysApplicableOrd` marks types where `PartialOrd` comparison can always reuse total `Ord` behavior safely.
- Unsafe specialization trait `UnsignedBytewiseOrd` marks one-byte unsigned representations whose lexicographic order matches raw byte order, including `bool`, `u8`, `NonZero<u8>`, `Option<NonZero<u8>>`, and `ascii::Char`.
- `SliceContains` provides default `iter().any()` search plus specialized `memchr` paths for `u8` and `i8`, and unrolled chunk checks for larger scalar types through `impl_slice_contains!`.
- Helper `chaining_impl` drives lexicographic comparisons and chained `PartialOrd` methods.
- Helper `as_underlying` transmutes `ControlFlow<bool>` to a byte to avoid inefficient discriminant checks in `lt`, `le`, `gt`, and `ge`.

## Control flow
Equality first checks length and returns `false` immediately for mismatches. Equal-length comparisons then use either the generic loop over raw pointers with `idx < len` or, for `BytewiseEq` element pairs, a single `compare_bytes` over `len * size_of::<T>()` bytes.

Generic lexicographic ordering computes `min(left.len(), right.len())`, slices both sides to that shared length to help bounds-check elimination, then walks index-by-index. Element comparison returns `ControlFlow::Continue` for equality and `Break(non_equal)` for the first difference. If all shared elements match, a length comparison decides prefix ordering.

For always-applicable `Ord` types, `PartialOrd::partial_cmp` returns `Some(SliceOrd::compare(...))`. For unsigned-bytewise types, `SliceOrd::compare` calls `compare_bytes` on the shared prefix and falls back to the length difference when bytes match. Specialized `SliceChain` for the same types maps that total ordering back into chained `lt`/`le`/`gt`/`ge` answers.

`SliceContains` defaults to `x.iter().any(|y| *y == *self)`. `u8` uses `memchr`, `i8` reinterprets the slice as bytes before `memchr`, and the macro-generated numeric/float/char impls scan chunks sized around 128 bits using a folded OR of equality results before checking the scalar remainder.

## Dependencies
- Uses sibling `from_raw_parts` and `memchr` for `i8` reinterpretation and byte search.
- Uses `crate::cmp::{self, BytewiseEq, Ordering}` for comparison traits, bytewise equality specialization, and ordering results.
- Uses `crate::intrinsics::compare_bytes` as the memcmp-like primitive for equality and lexicographic byte ordering.
- Uses `crate::marker::Destruct`, `crate::mem::SizedTypeProperties`, `crate::num::NonZero`, `crate::ops::ControlFlow`, and `crate::ascii`.
- Depends on Rust specialization attributes such as `default`, `#[rustc_specialization_trait]`, and const trait machinery.

## Integration points
- Public `[T]` comparison traits back all slice, array-by-reference, and many string/byte-slice comparison operations that rely on slice semantics.
- `BytewiseEq` and `UnsignedBytewiseOrd` connect slice comparisons to low-level memcmp-style intrinsics for optimized codegen.
- `SliceContains` is used by slice membership APIs outside this file while keeping fast paths private to the slice module.
- The chained `PartialOrd` methods integrate with compiler/library internal comparison lowering that can compose comparisons without materializing full `Option<Ordering>` in hot paths.

## Risks
- `UnsignedBytewiseOrd` is unsafe because implementors must have initialized one-byte layout and byte order identical to `Ord`; adding a wrong type would misorder slices.
- `as_underlying` relies on libcore-specific layout assumptions for `ControlFlow<bool>` and is intentionally non-obvious for codegen reasons.
- Raw pointer equality loops and `compare_bytes` calls depend on callers proving readability for `len` elements and non-overflowing byte sizes.
- The commented-out blanket `Ord` specialization is explicitly noted as unsound, showing that specialization boundaries here are delicate.
- `i8` search reinterprets signed bytes as `u8`; its safety depends on identical memory layout and read-only use.
- Floating-point `SliceContains` specialization must preserve `PartialEq` semantics, especially for `NaN`, while still using chunked equality folding.

## Test/build signals
- Const-comparison feature gates (`const_cmp`) indicate CTFE comparison behavior is under active test sensitivity.
- Optimized equality and ordering should be validated against generic element semantics for different element sizes, zero/empty slices, prefixes, and mismatch positions.
- `memchr` specializations need tests matching generic `contains` semantics for `u8` and `i8`.
- The file has no inline tests; expected coverage comes from standard library trait tests, slice API tests, const-eval tests, and codegen/performance-sensitive comparison tests.
