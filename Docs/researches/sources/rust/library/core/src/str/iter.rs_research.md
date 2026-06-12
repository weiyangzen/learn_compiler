# Research: sources/rust/library/core/src/str/iter.rs

## Purpose
Implements iterator types returned by `str` methods: character, byte, pattern split/match, line, whitespace, UTF-16 encoding, and escape iterators.

## Important APIs/data structures
Primary public structs include `Chars`, `CharIndices`, `Bytes`, `Split`, `RSplit`, `SplitTerminator`, `RSplitTerminator`, `SplitN`, `RSplitN`, `MatchIndices`, `RMatchIndices`, `Matches`, `RMatches`, `Lines`, `LinesAny`, `SplitWhitespace`, `SplitAsciiWhitespace`, `SplitInclusive`, `EncodeUtf16`, `EscapeDebug`, `EscapeDefault`, and `EscapeUnicode`. Internal state structs include `SplitInternal`, `SplitNInternal`, `MatchIndicesInternal`, and `MatchesInternal`. Macros generate repetitive pattern iterator wrappers.

## Control flow
`Chars` decodes forward and backward with UTF-8 validation helpers and accelerates `advance_by` by scanning byte chunks for non-continuation bytes. `CharIndices` tracks the byte offset by comparing iterator byte lengths before and after decoding. `Bytes` delegates to copied slice iteration and advertises trusted length/random access. Pattern iterators delegate to `Pattern::Searcher`, using forward or reverse searchers as trait bounds allow. Split variants track `start`, `end`, trailing-empty policy, and completion state. Lines and whitespace iterators compose split/filter/map adapters. `EncodeUtf16` buffers the second surrogate in `extra`. Escape iterators delegate to char escape adapters and implement `Display`.

## Dependencies
Depends on `str::pattern`, UTF-8 validation helpers, several local adapter types from `str`, `fmt`, many iterator traits/adapters, `NonZero`, `Try`, `slice`, and `char` escape types.

## Integration points
This file is the implementation backbone for many stable `str` methods. It integrates with `count.rs` for `Chars::count`, with pattern searchers for split/match APIs, and with unchecked UTF-8 conversion after boundary guarantees.

## Risks
Unsafe slicing assumes `Searcher` returns Unicode-boundary indices. `Chars::advance_by` must not stop inside a code point. Trusted iterator impls for `Bytes` must match exact slice behavior. Remainder methods are unstable but expose internal progress state.

## Test/build signals
No local tests. Signals include many stability attributes, `TrustedLen`, `TrustedRandomAccess`, deprecated `LinesAny`, and unstable remainder APIs. Tests should cover forward/reverse consistency, empty and trailing separators, UTF-8 boundary handling, surrogate pairs, and escape display output.
