# Research: sources/rust/library/core/src/str/traits.rs

## Purpose

`traits.rs` implements standard traits for primitive `str`. It defines byte-lexicographic comparison, indexing and mutable indexing through `SliceIndex<str>`, range-based string slicing semantics for both legacy and new range APIs, the generic `FromStr` parsing trait, and the `bool` parser.

## Important APIs and Data Structures

- Comparison traits: `Ord`, const-unstable `PartialEq`, `Eq`, and `PartialOrd` for `str`, all based on byte-slice comparisons.
- Indexing traits: const-unstable `Index<I>` and `IndexMut<I>` for any `I: SliceIndex<str>`.
- `SliceIndex<str>` implementations for `ops::RangeFull`, `ops::Range<usize>`, `range::Range<usize>`, `(ops::Bound<usize>, ops::Bound<usize>)`, `ops::RangeTo<usize>`, `ops::RangeFrom<usize>`, `range::RangeFrom<usize>`, `ops::RangeInclusive<usize>`, `range::RangeInclusive<usize>`, `ops::RangeToInclusive<usize>`, and `range::RangeToInclusive<usize>`.
- Pointer construction helpers inside range implementations use `ptr::slice_from_raw_parts`, `ptr::slice_from_raw_parts_mut`, and `unchecked_sub` after validating or asserting bounds.
- `FromStr`: const-unstable parsing trait with associated error type and `from_str`.
- `impl FromStr for bool`: accepts exactly `"true"` and `"false"` and otherwise returns `ParseBoolError`.

## Control Flow

`Index` and `IndexMut` delegate to the supplied `SliceIndex<str>` implementation. Safe `get` and `get_mut` methods for ranges first validate ordering, bounds through `is_char_boundary`, and inclusive-end conversion where applicable. If validation succeeds, they use unchecked pointer construction to return a `str` slice; otherwise they return `None`.

Panicking `index` and `index_mut` follow the same validation logic but call `super::slice_error_fail` when checks fail. This gives all range forms the detailed panic behavior implemented in `mod.rs`. Unchecked indexing methods assert only the range properties they can check without reading around raw pointers, then construct raw `str` slice pointers. Character-boundary validity remains part of the caller's unsafe contract for unchecked indexing.

Range variants mostly normalize into basic half-open byte ranges. `RangeTo` maps to `0..end`; `RangeFrom` maps to `start..len`; inclusive ranges convert to an exclusive end by adding one after ensuring the inclusive end is in bounds; exhausted inclusive ranges are handled by moving the start to the end. The `(Bound, Bound)` implementation delegates conversion to slice index helpers, then reuses the regular `str` range implementation.

`FromStr` itself has no default parsing logic. `str::parse` in `mod.rs` calls `FromStr::from_str`, and the local `bool` implementation pattern matches the full input string.

## Dependencies

This file depends on `ParseBoolError` from the same module, ordering types, `unchecked_sub`, `SliceIndex`, UB precondition assertions, raw pointer/slice construction, operation range types, and the newer `crate::range` APIs. It also depends on `str::is_char_boundary` and `super::slice_error_fail` provided by `mod.rs`.

## Integration Points

The `SliceIndex<str>` implementations are the backend for `&s[..]`, `&mut s[..]`, `str::get`, `str::get_mut`, `str::get_unchecked`, and deprecated unchecked slicing helpers in `mod.rs`. Comparison impls integrate `str` with sorting and equality throughout `core`. `FromStr` is re-exported from `mod.rs` and is used by `str::parse`; the `bool` impl provides the core boolean parsing behavior and associated `ParseBoolError` path.

## Risks

The main risk is constructing a `str` slice from byte offsets that are out of bounds or not UTF-8 boundaries. Safe paths must reject all invalid cases, while unchecked paths must preserve the exact unsafe preconditions documented by `str` APIs. Inclusive ranges are especially sensitive to overflow and exhausted-range handling. The new `crate::range` types must stay semantically aligned with the legacy `ops` range types. Comparison behavior is byte-lexicographic rather than locale-aware; changing it would break fundamental ordering guarantees. `FromStr` cannot produce borrowed output because it has no lifetime parameter, which is a design constraint callers must understand.

## Test and Build Signals

Build signals include successful const trait/index compilation under the relevant unstable gates and compatibility with both legacy `ops` ranges and new `crate::range` forms. Test signals should cover every supported range shape, mutable and immutable slicing, checked `get` returning `None`, panicking indexing diagnostics through `slice_error_fail`, inclusive end edge cases, exhausted inclusive ranges, unsafe precondition checking in UB-check builds, byte-lexicographic comparisons, and boolean parsing accepting only lowercase `"true"` and `"false"`.
