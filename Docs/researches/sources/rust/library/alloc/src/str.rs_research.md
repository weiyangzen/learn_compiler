# Research: sources/rust/library/alloc/src/str.rs

## Purpose

This file provides allocation-backed utilities for the `str` primitive in `alloc`. It re-exports allocation-free `core::str` APIs, implements string-producing slice concat/join, implements owned conversion traits for `str` and `String`, and adds `str` methods that require allocation: replacement, Unicode case mapping, ASCII case-copy helpers, boxed string conversions, and string repetition. It is the `str` side of the `alloc` string stack, while `string.rs` owns the growable `String` buffer.

## Important APIs and Data Structures

- Re-exports from `core::str`: parsers, pattern traits, iterators, UTF-8 constructors, split/match iterator types, escape iterators, `Utf8Error`, and unstable raw-parts APIs.
- `Concat<str> for [S]` and `Join<&str> for [S]` return `String` for slices of `Borrow<str>` elements. Joining uses `join_generic_copy` and then `String::from_utf8_unchecked`.
- Macros:
  - `specialize_for_lengths!` selects small separator-length loops for faster string joining.
  - `copy_slice_and_advance!` copies into an output slice and advances the remaining target.
- `join_generic_copy<B, T, S>` is an optimized exact-capacity join routine for copyable slice elements; in this file it is used for UTF-8 string bytes.
- `map_uppercase_sigma` implements the context-sensitive Unicode final-sigma lowercase rule.
- Trait impls connect `String` and `str`: `Borrow<str>`, `BorrowMut<str>`, and `ToOwned<Owned = String>`.
- Inherent `str` methods include `into_boxed_bytes`, `replace`, `replacen`, `to_lowercase`, unstable `word_to_titlecase`, `to_uppercase`, `into_string`, `repeat`, `to_ascii_uppercase`, and `to_ascii_lowercase`.
- `from_boxed_utf8_unchecked` converts `Box<[u8]>` to `Box<str>` without validation.
- `convert_while_ascii` is an unstable internal helper that converts an ASCII prefix in vectorizable chunks and returns the converted `String` prefix plus the untouched non-ASCII remainder.
- `replace_ascii` is an unsafe ASCII-to-ASCII fast path for `str::replace`.

## Control Flow

String slice joining borrows the first element once, computes the exact target length from separator count and borrowed element lengths, allocates a `Vec` with that capacity, copies the first slice, then fills spare capacity with separator/content pairs. The copy loop uses `MaybeUninit` slices and length-specialized separator paths to reduce bounds checks and improve small-separator performance. Because `Borrow` can be implemented inconsistently, the function uses checked target slicing and sets the final vector length to only the actually written prefix.

`replace` first asks the pattern for a UTF-8 representation. If both source and replacement are single ASCII bytes, it uses `replace_ascii`. Otherwise it picks a default capacity when replacement cannot shrink matches, then walks `match_indices`, copies unmatched ranges with unchecked slicing based on pattern-provided boundary guarantees, inserts replacement text, and finally appends the tail. `replacen` is the same flow bounded by `take(count)` and starts with a small default capacity.

Unicode case conversion first calls `convert_while_ascii` for a fast ASCII prefix. For the non-ASCII suffix, `to_lowercase` and `word_to_titlecase` push one to three mapped chars from `core::unicode::conversions`; uppercase sigma is handled through `map_uppercase_sigma`. `to_uppercase` similarly maps each non-ASCII char through uppercase conversion. ASCII-only case-copy helpers clone the `str` to `String` and call in-place ASCII mutation on the string slice.

Box/string conversions move ownership through boxed byte slices and unchecked UTF-8 conversions. `repeat` delegates to `[u8]::repeat` from `slice.rs` and wraps the resulting bytes as `String` without revalidation because repeating valid UTF-8 preserves validity.

## Dependencies

- `core::str::pattern::{Pattern, Utf8Pattern, Searcher, ReverseSearcher, DoubleEndedSearcher}` drives pattern-based replacement and pattern metadata.
- `core::unicode::conversions` provides Unicode case mapping tables.
- `core::{mem, ptr}` and `core::mem::MaybeUninit` support optimized allocation and copying paths.
- `crate::string::String`, `crate::vec::Vec`, and `crate::boxed::Box` provide owned allocation-backed outputs.
- `crate::slice::{Concat, Join, SliceIndex}` links string joining and indexing to the slice extension layer.
- `crate::borrow::ToOwned` establishes `str`'s owned form as `String`.

## Integration Points

- `String` depends on this module for `Utf8Error`, `from_utf8_unchecked_mut`, `from_boxed_utf8_unchecked`, `FromStr`, `CharIndices`, and `Chars`.
- `slice.rs` provides `[u8]::repeat`, `Concat`, and `Join`, which this file specializes for text outputs.
- The `Pattern`/`Searcher` APIs from core provide the correctness contract that match ranges are valid UTF-8 boundaries and cover replacement/removal flows safely.
- `str::ToOwned` and `String`'s `Borrow<str>`/`BorrowMut<str>` impls make `String` interoperate with generic borrowed string APIs throughout `alloc`.
- `convert_while_ascii` is explicitly public only for internal/codegen verification, so codegen tests can lock in autovectorization behavior for string case conversion.

## Risks

- Unsafe UTF-8 wrappers (`String::from_utf8_unchecked`, `from_boxed_utf8_unchecked`, unchecked slicing in replacement) rely on upstream invariants: original `str` validity, pattern boundary guarantees, and ASCII-preserving transforms.
- `join_generic_copy` must defend against non-deterministic `Borrow` implementations; a shrink between length calculation and copy can leave unwritten spare capacity, so the final `set_len` uses the actual written amount.
- Unicode casing is not locale-sensitive by design; changing this behavior would affect compatibility and documented semantics.
- `convert_while_ascii` requires the supplied conversion function to map ASCII to ASCII. Violating that safety precondition would make unchecked `String` construction invalid.
- Replacement with patterns that can match zero-length ranges depends on core pattern iterator behavior; incorrect range advancement would risk infinite loops or unexpected output.

## Test/Build Signals

- Rustdoc examples cover replace/replacen, lower/upper/title casing, boxed conversions, repetition, and ASCII case copies.
- Unicode tests should include Greek sigma word-final behavior, multi-char case expansions, non-cased scripts, and mixed ASCII/non-ASCII prefixes to exercise `convert_while_ascii`.
- Pattern tests should cover char patterns, string patterns, no matches, multiple matches, limited replacements, and single-byte ASCII fast paths.
- Build signals include feature gates for `titlecase`, `str_internals`, `str_from_raw_parts`, `slice_concat_ext`, and `no_global_oom_handling`.
- Safety-sensitive tests should run under Miri or equivalent for join, boxed conversions, and replacement paths that use unchecked slicing or manual vector length updates.
