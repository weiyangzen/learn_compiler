# Research: sources/rust/library/alloctests/tests/str.rs

## Purpose

This file is a broad regression suite for `str` and string-slice behavior in the allocation tests. It covers comparison, searching, joining, indexing, slicing, UTF-8 validation, iterators, trimming, case conversion, pattern searchers, raw pointer access, boundary helpers, and historical issue regressions.

## Important APIs/data structures

- Direct `str` APIs under test include `find`, `rfind`, `contains`, `starts_with`, `ends_with`, `split_at`, `split_at_mut`, `trim*`, `replace`, `replacen`, `repeat`, `lines`, `split*`, `rsplit*`, `match_indices`, `char_indices`, `chars`, `bytes`, `encode_utf16`, `escape_*`, `floor_char_boundary`, and `ceil_char_boundary`.
- UTF-8 tests use `std::str::{from_utf8, from_utf8_unchecked}` and intentionally allow `invalid_from_utf8` at the crate item level.
- `slice_index` is a nested module that systematically tests `Index` and `IndexMut` for ranges, inclusive ranges, open-ended ranges, boundary checks, and panic diagnostics.
- The `pattern` module uses unstable/internal pattern APIs such as `Pattern`, `Searcher`, `ReverseSearcher`, and `SearchStep` to validate forward and reverse searcher coverage.
- `generate_iterator_test!` creates compact repeated iterator tests for split-like iterators.
- Helper routines such as `s`, `check_contains_all_substrings`, and test macros for concat/join reduce duplication.

## Control flow

The tests are mostly independent `#[test]` functions. Early sections validate simple equality, collection, conversion, concat, join, search, and replace behavior. The slicing section generates many success and panic cases, including Unicode boundary failures and long-string diagnostics. Middle sections exercise UTF-8 validation and error metadata, pointer and byte views, split iterators, escaping, ordering, and character decoding. Later sections target pattern searcher behavior, iterator shapes, multiline string literals, const pointer behavior, UTF-8 tables, and boundary rounding helpers.

## Dependencies

The file uses `std::assert_matches`, `std::borrow::Cow`, `std::cmp::Ordering::{Equal, Greater, Less}`, and `std::str` conversion APIs. Several tests depend on allocation-backed `String`, `Vec`, `Box<str>`, and `Cow` conversions. Configuration gates skip costly cases under Miri and skip one large OOM-prone slice-index test under Emscripten.

## Integration points

This suite integrates with the standard `#[test]` harness and the alloc test crate's access to string and vector allocation types. It also tests panic messages and exact iterator outputs, so it functions as a compatibility layer for public `str` API behavior. The pattern module is an integration point with the standard-library pattern-search implementation because it validates both accepted matches and rejected ranges cover the full haystack.

## Risks

Many tests assert exact panic behavior or exact replacement output, so library changes to diagnostics or Unicode semantics can require deliberate updates. Several cases use unsafe APIs (`get_unchecked`, `from_utf8_unchecked`, pointer reads) and therefore assume the test inputs are valid for the checked operation. Long iterator and Unicode decoding tests are skipped under Miri because exhaustive character-space checks are expensive. Pattern API tests are sensitive to unstable internals and searcher coverage invariants.

## Test/build signals

The file is itself a test module: successful compilation and execution of the `#[test]` functions is the primary signal. Expected panic cases are marked with `#[should_panic]`, while slow or platform-problematic cases use `#[cfg_attr(miri, ignore)]` and `#[cfg_attr(target_os = "emscripten", ignore)]`. No standalone command is specified in the file.
