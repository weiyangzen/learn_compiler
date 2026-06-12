# Research: sources/rust/library/core/src/bstr/traits.rs

## Purpose

`bstr/traits.rs` implements comparison, hashing, and indexing traits for `ByteStr`. It also defines internal macros that generate cross-type equality and ordering impls between `ByteStr` and byte/string-like borrowed forms while avoiding impls known to cause inference failures.

## Important APIs and Data Structures

- `impl Ord`, `PartialOrd`, `PartialEq<ByteStr>`, `Eq`, and `Hash for ByteStr` delegate to the underlying `[u8]`.
- `impl_partial_eq!` generates symmetric `PartialEq` impls between a `ByteStr` side and another `AsRef<[u8]>` type.
- `impl_partial_eq_ord!` extends that with symmetric `PartialOrd`, though the current file does not use it for the listed omitted cases.
- `impl_partial_eq_n!` generates const-generic symmetric `PartialEq` impls for array reference forms.
- Generated equality covers `ByteStr` with `[u8]`, `&[u8]`, `str`, `&str`, `[u8; N]`, and `&[u8; N]`.
- `Index` and `IndexMut` for `ByteStr` dispatch through `SliceIndex<ByteStr>`.
- `SliceIndex<ByteStr>` is implemented for full range, `usize`, and many range forms through `impl_slice_index!`.

## Control Flow

Comparison and hashing methods immediately delegate to `self.0`, preserving byte-slice ordering, equality, and hash semantics. Macro-generated equality converts the non-`ByteStr` operand with `as_ref()` and compares byte slices to `ByteStr::as_bytes()`.

Indexing calls the `SliceIndex<ByteStr>` implementation for the supplied index. `usize` indexing delegates to byte-slice indexing and returns `u8`. Range indexing delegates to `[u8]` range indexing and then converts the resulting byte slice back to `ByteStr` with `from_bytes` or `from_bytes_mut`. Unchecked indexing casts the `ByteStr` raw pointer to a `[u8]` raw pointer, delegates to the underlying slice index, and casts range outputs back to `ByteStr`.

## Dependencies

The file depends on `crate::bstr::ByteStr`, `Ordering`, `hash`, range and ops types, and `crate::slice::SliceIndex`. Its macros are exported and then re-exported for internal use through `bstr/mod.rs`.

## Integration Points

This file supplies the behavior that makes `ByteStr` act like a byte slice for ordering, equality, hashing, and indexing. `bstr/mod.rs` re-exports the macros for other byte-string implementations and relies on these trait impls for ergonomic comparisons against `str` and byte slices. Slice indexing integration allows all standard range syntax to return either a byte or another `ByteStr`.

## Risks

The unsafe `SliceIndex<ByteStr>` impls must exactly mirror `[u8]` indexing rules. Raw pointer casts are sound only because `ByteStr` is transparent over `[u8]`; any representation change in `mod.rs` would require revisiting this file. Some `PartialOrd` impls are intentionally omitted to avoid inference failures, so adding generated ordering broadly can harm type inference. Macro exports also create a wider internal surface that must maintain hygiene and stability attributes.

## Test and Build Signals

Signals include equality tests against byte slices, byte arrays, `str`, and references in both directions; ordering and hashing equivalence with `[u8]`; indexing tests for `usize`, full range, exclusive/inclusive ranges, `RangeFrom`, `RangeTo`, and bound pairs; mutable indexing tests; panic behavior matching slices; and compile-fail or inference tests around omitted `PartialOrd` impls.
