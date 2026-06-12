# Research: sources/rust/library/alloc/src/vec/partial_eq.rs

## Purpose

`partial_eq.rs` supplies the `PartialEq` interoperability impls for `Vec` against other vector, slice, array, and `Cow<[T]>` forms. It keeps equality semantics delegated to slice comparison while centralizing many cross-type impls behind one macro.

## Important APIs/Data Structures

- `__impl_slice_eq1!` generates `PartialEq<$rhs> for $lhs` implementations.
- Generated impls cover `Vec<T, A1>` vs `Vec<U, A2>`, borrowed and mutable slices, slice DSTs, fixed-size arrays and array references, plus `Cow<'_, [T]>` combinations when global OOM handling is available.
- The impls are const-enabled where supported via `#[rustc_const_unstable(feature = "const_cmp")]`.

## Control Flow

Each generated `eq` and `ne` method converts both operands to slices with `self[..]` and `other[..]`, then delegates to slice equality. The macro accepts optional generic variables, optional const qualification, optional extra bounds such as `T: Clone` for `Cow`, and stability attributes that are emitted onto the generated impl.

## Dependencies

The file depends on `super::Vec`, `crate::alloc::Allocator`, and conditionally `crate::borrow::Cow`. Runtime comparison behavior depends entirely on slice `PartialEq` for element-wise comparison.

## Integration Points

`mod.rs` includes this module unconditionally, so these impls become part of the public `Vec` trait surface. They interact with allocator-parameterized `Vec<T, A>` without requiring allocator equality, because equality is based only on initialized elements.

## Risks

Macro expansion can silently introduce overlapping impl conflicts if new comparison forms are added elsewhere. Delegating through indexing requires both sides to support slice coercion exactly as assumed. Omitting less common array/slice impls is intentional to limit code bloat, so adding them can affect compile times and coherence.

## Test/Build Signals

Signals include successful `alloc` crate coherence checks, const comparison tests for enabled impls, and ordinary collection equality tests such as `Vec == [T]`, `&[T] == Vec`, and allocator-parameterized `Vec` equality. `Cow` impls are only built when `not(no_global_oom_handling)`.
