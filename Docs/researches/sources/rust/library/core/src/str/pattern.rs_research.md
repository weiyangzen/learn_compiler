# Research: sources/rust/library/core/src/str/pattern.rs

## Purpose

`pattern.rs` implements the unstable generic string Pattern API that backs stable `str` methods such as `find`, `contains`, `split`, `matches`, `strip_prefix`, and trimming. It defines the contracts for pattern construction and forward/reverse searching, provides implementations for `char`, character arrays and slices, predicates, `&&str`, and `&str`, and contains the optimized substring search machinery used by `&str` patterns.

## Important APIs and Data Structures

- `Pattern`: a builder trait with associated `Searcher<'a>` plus convenience operations for containment, prefix/suffix checks, prefix/suffix stripping, and optional `Utf8Pattern` inspection.
- `Utf8Pattern`: describes pattern values representable as either `StringPattern(&str)` or `CharPattern(char)`.
- `SearchStep`: the stream item emitted by searchers, with `Match(a, b)`, `Reject(a, b)`, and `Done`.
- Unsafe searcher traits: `Searcher<'a>`, `ReverseSearcher<'a>`, and marker `DoubleEndedSearcher<'a>`. The unsafe contract is that all emitted ranges are adjacent/non-overlapping as required and lie on valid UTF-8 boundaries.
- `CharSearcher`: stateful `char` searcher with forward and reverse fingers, cached UTF-8 encoding, and memchr/memrchr-accelerated `next_match` paths.
- `MultiCharEq` and wrappers: internal abstraction over `FnMut(char) -> bool`, `[char; N]`, `&[char; N]`, and `&[char]`, feeding `MultiCharEqSearcher` and public wrapper searchers `CharArraySearcher`, `CharArrayRefSearcher`, `CharSliceSearcher`, and `CharPredicateSearcher`.
- `StrSearcher`: associated searcher for `&str`, with an `EmptyNeedle` state for empty pattern semantics and `TwoWaySearcher` for non-empty substring search.
- `TwoWaySearcher`: stores critical factorization positions, period, byte-set fingerprint, forward/reverse cursors, and short-period memory for the two-way string matching algorithm.
- `TwoWayStrategy`, `MatchOnly`, and `RejectAndMatch`: strategy layer that lets the same core algorithm either return matches quickly or emit regular reject/match `SearchStep`s.
- Optional SIMD helpers: `simd_contains` and `small_slice_eq` accelerate short `&str` containment on selected targets.

## Control Flow

Pattern use starts when a `str` method calls `pat.into_searcher(haystack)`. The returned searcher exposes `next` for full match/reject streams and optimized `next_match` or `next_match_back` for APIs that only need match positions. `Pattern` default methods are simple consumers of those streams unless an implementation overrides them for faster byte-slice checks.

`char` search constructs a UTF-8 encoded needle and maintains front/back byte cursors. Its stepwise `next`/`next_back` decode one scalar value using `chars`, while `next_match` and `next_match_back` search for the last encoded byte with `memchr`/`memrchr` and then verify the full encoded character. The implementation permits temporary cursor positions that are not UTF-8 boundaries inside optimized match search, but exits only with valid positions.

Character array, slice, and predicate patterns use `MultiCharEqSearcher` over `char_indices`. Each step obtains the current char and computes its byte length from iterator state, then emits either a single-character match or reject. The wrapper macros forward `Pattern`, `Searcher`, and `ReverseSearcher` methods while preserving public associated searcher names.

`&str` patterns special-case empty needles, one-byte needles, prefix/suffix checks, and short SIMD-capable containment. Non-empty general search uses `TwoWaySearcher`. The two-way algorithm computes maximal suffixes in both lexical orders, derives critical factorization and period data, then searches by checking the right side of the needle followed by the left side. The byte-set fingerprint skips windows whose tail or front byte cannot appear in the needle. Reverse search mirrors the process with a reverse critical factorization and an independent end cursor.

When full `SearchStep` streams are needed, `RejectAndMatch` returns early after skipped regions and `StrSearcher` adjusts reject endpoints to UTF-8 character boundaries before exposing them. `MatchOnly` bypasses reject production and returns only the next match, which is used by `find`, `contains`, `matches`, and related methods.

## Dependencies

The file depends on `crate::cmp::Ordering`, `TryInto`, slice `memchr`/`memrchr`, formatting, target SIMD modules under conditional compilation, and surrounding `str` iterator types such as `CharIndices`. It relies on `str::is_char_boundary`, byte-slice comparisons, and safe UTF-8 invariants of `&str` haystacks and needles.

## Integration Points

This file is consumed directly by `mod.rs` through `Pattern`, `Searcher`, `ReverseSearcher`, and `DoubleEndedSearcher`. Stable `str` APIs expose the behavior of this unstable module indirectly: search, split, match iteration, trimming, and stripping all depend on these implementations. Searcher output also feeds unsafe slicing in `str` methods, so its contracts are part of the safety boundary for the public string API.

## Risks

The key safety risk is returning byte ranges that are not UTF-8 boundaries or that overlap incorrectly. The `Searcher` and `ReverseSearcher` traits are unsafe for this reason, and `str` callers trust them. Empty-needle behavior is subtle because it alternates zero-length matches with rejected characters and has special termination state for empty haystacks. Forward and reverse search can legitimately differ for overlapping string patterns such as `"aa"` in `"aaa"`, so `DoubleEndedSearcher` must only be implemented where the two directions are equivalent. The two-way implementation is performance-critical and depends on correct period, memory, and cursor updates; off-by-one errors can skip matches, duplicate matches, or underflow reverse search. SIMD containment paths must never read outside haystack bounds and must return `None` for degenerate cases they cannot handle safely.

## Test and Build Signals

Build signals include successful compilation on targets with and without the SIMD configurations, plus stable exposure through `str` methods despite the module-level unstable feature. Test signals should cover `char`, predicate, char-array, char-slice, `&&str`, and `&str` patterns; empty needles; overlapping needles; prefix/suffix stripping; forward and reverse search differences; double-ended iteration only for valid patterns; Unicode haystacks with multibyte boundaries; one-byte and multi-byte `char` memchr paths; and short-needle SIMD fallbacks versus two-way search results.
