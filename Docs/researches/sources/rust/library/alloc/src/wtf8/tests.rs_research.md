# Research: sources/rust/library/alloc/src/wtf8/tests.rs

## Purpose

`wtf8/tests.rs` is the unit-test suite for `alloc::wtf8`. It validates `CodePoint`, borrowed `Wtf8`, and owned `Wtf8Buf` behavior, especially preservation and normalization of unpaired UTF-16 surrogates.

## Important APIs/Data Structures

- Tests exercise `CodePoint::{from_u32, to_u32, to_lead_surrogate, to_trail_surrogate, from_char, to_char, to_char_lossy}`.
- `Wtf8Buf` coverage includes construction, UTF-16 conversion, push APIs, `push_wtf8`, truncation, `into_string`, `into_string_lossy`, collection, extension, display/debug, clone-in, ASCII case mutation, and unsafe byte extension behavior.
- Borrowed `Wtf8` coverage includes `from_str`, `len`, slicing, `ascii_byte_at`, `code_points`, `as_str`, `to_string_lossy`, `encode_wide`, and boundary checking.

## Control Flow

The tests build small WTF-8 buffers from strings, byte slices, UTF-16 words, and code points. They assert exact byte encodings for valid UTF-8, isolated surrogates, and lead/trail surrogate pairing at concatenation boundaries. Panic tests verify invalid truncation and slicing boundaries. Later tests validate that the `is_known_utf8` flag remains true for pure UTF-8 additions and false after surrogate-containing or unchecked WTF-8 additions.

## Dependencies

The file imports `realalloc::string::ToString` and `super::*`, so it depends on the tested module plus the allocation test crate setup that aliases or imports the real allocation library.

## Integration Points

The tests are compiled when `wtf8/mod.rs` is included in test mode. They complement OS-string and core WTF-8 tests by checking heap-backed operations and allocation-backed conversions.

## Risks

The suite relies on exact WTF-8 byte sequences, so changes to encoding or surrogate normalization semantics will fail visibly. It includes unsafe construction from bytes; incorrect test bytes could mask invalid invariants. Tests containing non-BMP characters also exercise source encoding assumptions.

## Test/Build Signals

Passing this file signals correct WTF-8 behavior for construction, mutation, conversion, iteration, slicing, boundary panics, and lossy formatting. It should run under the `alloctests` harness and under normal `alloc` unit-test builds where this internal module is compiled for tests.
