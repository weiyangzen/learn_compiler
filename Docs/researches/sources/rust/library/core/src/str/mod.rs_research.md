# Research: sources/rust/library/core/src/str/mod.rs

## Purpose

`mod.rs` is the central `core::str` module surface. It wires the internal string submodules together, re-exports the public `str` iterator, conversion, parse, UTF-8 error, pattern, and lossy UTF-8 types, and implements most inherent methods on primitive `str`. The file is the main API layer for safe and unsafe byte-to-string conversion, UTF-8 boundary-aware slicing, string iteration, pattern search adapters, trimming, ASCII-only helpers, escaping, parsing, and substring range discovery.

## Important APIs and Data Structures

- Module structure and exports: private `converts`, `count`, `error`, `iter`, `traits`, `validations`, and `lossy`; public `pattern`; re-exports for `from_utf8`, `from_utf8_mut`, unchecked UTF-8 conversions, `Utf8Error`, `ParseBoolError`, `FromStr`, iterator structs, match/split iterator structs, `Utf8Chunk`, `Utf8Chunks`, and unstable string internals.
- Slice diagnostics: `slice_error_fail`, `slice_error_fail_ct`, and `slice_error_fail_rt` centralize panic behavior for invalid string slicing. Runtime errors distinguish out-of-bounds starts, out-of-bounds ends, reversed ranges, and indices inside UTF-8 code points.
- UTF-8 and byte access: `len`, `is_empty`, `from_utf8`, `from_utf8_mut`, `from_utf8_unchecked`, `from_utf8_unchecked_mut`, `is_char_boundary`, `floor_char_boundary`, `ceil_char_boundary`, `as_bytes`, `as_bytes_mut`, `as_ptr`, and `as_mut_ptr`.
- Slicing helpers: `get`, `get_mut`, `get_unchecked`, `get_unchecked_mut`, deprecated `slice_unchecked` and `slice_mut_unchecked`, plus `split_at`, `split_at_mut`, and checked/unchecked split-at variants.
- Iteration and encoding: `chars`, `char_indices`, `bytes`, `split_whitespace`, `split_ascii_whitespace`, `lines`, deprecated `lines_any`, and `encode_utf16`.
- Pattern-facing APIs: `contains`, `starts_with`, `ends_with`, `find`, `rfind`, `split`, `split_inclusive`, `rsplit`, `split_terminator`, `rsplit_terminator`, `splitn`, `rsplitn`, `split_once`, `rsplit_once`, `matches`, `rmatches`, `match_indices`, and `rmatch_indices`.
- Trimming and stripping: Unicode whitespace `trim`, `trim_start`, `trim_end`, deprecated left/right aliases, pattern-based `trim_matches`, `trim_start_matches`, `trim_end_matches`, deprecated left/right match aliases, `strip_prefix`, `strip_suffix`, unstable `strip_circumfix`, `trim_prefix`, and `trim_suffix`.
- Miscellaneous helpers: `parse`, ASCII checks/conversions/case transforms, ASCII whitespace trimming, escape iterators, unstable `substr_range`, `as_str`, `AsRef<[u8]>`, `Default` for `&str` and `&mut str`, and ZST function adapter structs for iterator mapping/filtering.

## Control Flow

The module uses a thin-public-wrapper pattern. Inherent `str` methods usually delegate to byte slices, iterator constructors, the `Pattern` API, or local checked helpers. Safe byte-to-`str` conversions call conversion functions re-exported from `converts`; unchecked variants document and rely on callers preserving UTF-8 invariants.

String slicing flows through `SliceIndex<str>` implementations in `traits.rs` via `get`/`get_mut`/indexing, while `split_at_checked` and `split_at_mut_checked` perform a direct `is_char_boundary` test before constructing slices with unchecked split helpers. Panicking APIs call `slice_error_fail`, which uses `const_eval_select` when available so const evaluation emits a compact panic while runtime builds produce precise diagnostics.

Pattern APIs delegate to `Pattern::into_searcher` and the `Searcher`, `ReverseSearcher`, or `DoubleEndedSearcher` contracts. Match-producing methods use returned byte ranges directly through `get_unchecked`, relying on the unsafe searcher traits to guarantee UTF-8 boundaries. Split-family APIs initialize shared `SplitInternal` or `SplitNInternal` state and wrap it in the exported iterator types from `iter`.

Trimming methods are implemented as searches for the first or last rejected region. For example, `trim_start_matches` advances until a reject is found, `trim_end_matches` uses reverse reject search, and `trim_matches` requires a double-ended searcher so both ends can be trimmed consistently. ASCII mutation methods temporarily expose mutable bytes because changing only ASCII case preserves UTF-8 validity.

## Dependencies

This file depends on the local `str` submodules for conversion, errors, iterators, parsing traits, validation internals, and lossy UTF-8 chunking. It imports the pattern traits and searcher traits from `self::pattern`, `char` escape adapters, range types, slice indexing, UB precondition checks, ASCII support, and memory utilities. It depends heavily on byte-slice behavior for ASCII checks, split mechanics, pointer/range calculations, and default empty mutable string construction.

## Integration Points

`mod.rs` is the integration point between primitive `str` and the rest of `core`. It exposes the API consumed by `std::str`, `String`, parser code using `FromStr`, formatting/escaping code, slice indexing syntax, and all user-facing string search/split operations. Its methods rely on `pattern.rs` for generic matching and on `traits.rs` for indexing semantics. It also exposes unstable internals such as `next_code_point` and `utf8_char_width` for other core internals.

## Risks

The largest risk is violating `str`'s UTF-8 invariant through unchecked slicing, mutable byte access, or incorrect searcher indices. Pattern methods intentionally trust `Searcher` implementations, so a bad searcher can make safe `str` APIs slice at invalid boundaries. Panic diagnostics must preserve historical and const/runtime behavior, including subtle ordering where an index inside a character can be reported before an inclusive-range end overflow. ASCII helpers are safe only because they restrict mutations to byte-preserving UTF-8 operations. Deprecated aliases and unstable APIs add compatibility pressure despite being thin wrappers.

## Test and Build Signals

Useful build signals include successful `core` compilation with const-stable/unstable attributes, panic strategy variants including immediate abort, and target configurations that expose or hide unstable internals. Test signals should cover UTF-8 conversion success and error offsets, boundary and out-of-bounds slicing panics, checked split behavior, forward and reverse pattern operations, empty-pattern splitting, Unicode and ASCII whitespace differences, ASCII case mutation preserving non-ASCII bytes, escape iterator output, and pointer-based `substr_range` behavior.
