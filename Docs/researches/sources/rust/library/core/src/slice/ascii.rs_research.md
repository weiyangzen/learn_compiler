# Research: sources/rust/library/core/src/slice/ascii.rs

## Purpose
This file implements ASCII-focused inherent methods for `[u8]`, the `EscapeAscii` iterator/display adapter, and platform-sensitive ASCII validation routines. It is the byte-slice layer behind APIs such as `is_ascii`, ASCII case folding, ASCII whitespace trimming, and escaped byte-string formatting.

## Important APIs/data structures
- `[u8]::is_ascii` checks whether all bytes are in `0..=127`, using a const-compatible public wrapper around an architecture-selected helper.
- Unstable `[u8]::as_ascii` and unsafe `[u8]::as_ascii_unchecked` expose a slice of `ascii::Char` after validation or caller-guaranteed validation.
- `[u8]::eq_ignore_ascii_case` performs allocation-free ASCII case-insensitive equality; on x86_64 with SSE2 it can compare chunks before falling back to the scalar loop.
- `[u8]::make_ascii_uppercase` and `make_ascii_lowercase` mutate bytes in place using per-byte `u8` ASCII case conversion.
- `[u8]::escape_ascii` returns `EscapeAscii<'_>`, a lazy iterator over escaped bytes.
- `[u8]::trim_ascii_start`, `trim_ascii_end`, and `trim_ascii` remove leading/trailing `u8::is_ascii_whitespace` bytes in const-friendly loops.
- `EscapeAscii<'a>` stores `iter::FlatMap<super::Iter<'a, u8>, ascii::EscapeDefault, EscapeByte>` and implements `Iterator`, `DoubleEndedIterator`, `FusedIterator`, `Display`, and `Debug`.
- Internal validation helpers include `is_ascii_simple`, generic SWAR/usize-at-a-time `is_ascii`, x86_64 SSE2 `is_ascii_sse2`, and loongarch64 LSX-oriented `is_ascii`.

## Control flow
Public byte-slice methods generally perform a small precondition check and then dispatch to a scalar or optimized helper. `eq_ignore_ascii_case` first rejects unequal lengths, then uses a 16-byte chunk path on SSE2 targets when the input is large enough, otherwise walking both slices byte-by-byte. The chunk path compares fixed arrays branchlessly, then checks a tail by reloading the final chunk when needed.

Case conversion uses explicit `while` loops over indices so the functions remain usable in const contexts. The trim functions avoid indexing and instead repeatedly pattern-match leading or trailing bytes, stopping at the first non-ASCII-whitespace byte and returning the remaining subslice.

`EscapeAscii` delegates ordinary iteration to the inner `FlatMap`, but its `Display` implementation disassembles the flat-map state into front, remaining slice, and back. It writes any pending escaped bytes, then fast-paths contiguous printable non-escaped ASCII as a UTF-8 string before formatting individual escaped bytes, then writes the pending back iterator.

`is_ascii` is selected by `cfg`. The generic path uses `const_eval_select`: const evaluation uses `is_ascii_simple`, while runtime uses initial unaligned word load, aligned middle word loads, and a final unaligned word load with a high-bit mask. The x86_64 path uses scalar usize chunks for small inputs and SSE2 loads/masks for larger inputs. The loongarch64 LSX path uses chunked loops structured to encourage vectorized high-bit testing.

## Dependencies
- Uses `core::ascii::EscapeDefault` and `crate::ascii::{self, Char, escape_default}` for escaped-byte generation and ASCII character typing.
- Uses `crate::fmt::{self, Write}` for `Display` and `Debug` support.
- Uses `crate::{iter, ops}` for iterator and `Try` forwarding in `EscapeAscii`.
- Uses `crate::intrinsics::const_eval_select` where architecture paths need separate const and runtime implementations.
- Uses architecture intrinsics from `crate::arch::x86_64` for SSE2 validation on matching targets.
- Relies on sibling slice iterator type `super::Iter<'a, u8>` inside `EscapeAscii`.

## Integration points
- These methods are inherent on `[u8]`, so they surface through byte slices and byte string literals throughout `core`, `std`, and downstream code.
- `is_ascii_simple` is `#[doc(hidden)]` and unstable under `str_internals`, indicating use by internal string/byte validation paths.
- `EscapeAscii` is the iterator and formatting backend for byte-slice ASCII escaping, including `.to_string()` behavior through `Display`.
- `as_ascii`/`as_ascii_unchecked` integrate the newer `ascii::Char` type with raw byte slices.
- Architecture-specific `cfg` blocks integrate standard slice APIs with target codegen and SIMD capabilities without changing the public signature.

## Risks
- `as_ascii_unchecked` is unsafe because non-ASCII bytes transmuted to `ascii::Char` are undefined behavior.
- The generic word-at-a-time validator depends on pointer alignment, valid unaligned reads, and slice length invariants; errors would affect a very common predicate.
- `const_eval_select` paths must remain behaviorally identical between const evaluation and runtime optimized implementations.
- `eq_ignore_ascii_case_chunks` relies on caller invariants that lengths match and are at least the chunk size; violating those assumptions can silently skip necessary comparisons.
- `Display` uses unchecked UTF-8 conversion for printable ASCII prefixes; its prefix calculation must continue to guarantee ASCII-only bytes.
- The ASCII whitespace definition intentionally differs from Unicode `str::trim`, so tests must preserve that documented behavior.

## Test/build signals
- The file contains many rustdoc examples for public byte-slice APIs and formatting behavior.
- Architecture-specific paths imply build/test coverage must include generic, x86_64 SSE2, and loongarch64 LSX configurations where available.
- Comments explicitly mention assembly sensitivity for `is_ascii_simple`, signaling codegen/assembly regression tests outside this file.
- Const stability annotations on `is_ascii`, case conversion, trimming, and equality make CTFE behavior part of the expected test matrix.
