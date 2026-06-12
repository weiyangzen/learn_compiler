# Research: sources/rust/library/core/src/str/lossy.rs

## Purpose
Implements chunked lossy UTF-8 decoding for byte slices. It yields alternating valid UTF-8 substrings and invalid byte fragments without allocating, enabling callers to build lossy output or debug representations.

## Important APIs/data structures
`[u8]::utf8_chunks()` returns `Utf8Chunks`. `Utf8Chunk` stores `valid: &str` and `invalid: &[u8]` with accessors. Internal `Debug<'a>` formats arbitrary bytes as an escaped string. `Utf8Chunks` stores the remaining source slice.

## Control flow
`Utf8Chunks::next` returns `None` once the source is empty. It scans bytes, fast-pathing ASCII, uses `utf8_char_width` and explicit UTF-8 range checks for 2-, 3-, and 4-byte sequences, and stops at malformed or incomplete sequences. It splits the inspected prefix into valid and invalid pieces, advances `source` to the remainder, and converts the valid prefix with `from_utf8_unchecked`.

## Dependencies
Uses `EscapeDebugExtArgs`, `from_utf8_unchecked`, `utf8_char_width`, `fmt`, `Formatter`, `Write`, and `FusedIterator`.

## Integration points
Supports public `slice::utf8_chunks` and internal formatting of arbitrary byte slices. `Utf8Error` docs show similar lossy decoding patterns, while this iterator provides the reusable implementation.

## Risks
The scanner's index arithmetic must keep `i <= source.len()` while using `safe_get` for speculative continuation checks. Incorrect UTF-8 range checks would either accept invalid strings or split valid code points. Debug formatting reparses valid chunks through `char_indices`.

## Test/build signals
No local tests. Signals include stable `utf8_chunks` since 1.79 and unstable `str_internals` debug helper. Tests should cover ASCII-only, valid multi-byte, isolated continuation bytes, overlong/surrogate/out-of-range starts, incomplete tail sequences, and debug escaping.
