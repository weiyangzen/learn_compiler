# Research: sources/rust/library/alloc/src/wtf8/mod.rs

## Purpose

`wtf8/mod.rs` is the heap-allocated counterpart to `core::wtf8`. It implements `Wtf8Buf`, an owned growable WTF-8 buffer used internally for platform string representations that must preserve unpaired UTF-16 surrogates while still handling valid UTF-8 efficiently.

## Important APIs/Data Structures

- `Wtf8Buf { bytes: Vec<u8>, is_known_utf8: bool }` stores encoded bytes and a cache flag indicating known UTF-8 validity.
- Constructors include `new`, `with_capacity`, unsafe `from_bytes_unchecked`, `from_string`, `from_str`, and `from_wide`.
- Mutation APIs include `clear`, `reserve`, `try_reserve`, `reserve_exact`, `shrink_to_fit`, `shrink_to`, `push_str`, `push_wtf8`, `push_char`, `push(CodePoint)`, `truncate`, and unsafe `extend_from_slice_unchecked`.
- Conversion APIs include `as_slice`, `as_mut_slice`, `into_bytes`, `into_string`, `into_string_lossy`, `into_box`, `from_box`, and `leak`.
- Trait impls include `Deref<Target = Wtf8>`, `DerefMut`, `Debug`, `Display`, `Clone`, ordering/equality derives, `FromIterator<CodePoint>`, `Extend<CodePoint>`, and `Hash`.
- Helper functions include `to_owned`, `to_string_lossy`, `clone_into`, and `decode_surrogate_pair`.

## Control Flow

UTF-8 inputs set `is_known_utf8 = true` and store bytes directly. `from_wide` decodes UTF-16, pushes valid scalar values as chars, and encodes unpaired surrogates as WTF-8 code points while clearing the UTF-8 flag. `push` and `push_wtf8` detect a final lead surrogate followed by an incoming trail surrogate and replace that boundary pair with one supplementary Unicode scalar. Lossless conversion to `String` succeeds if the buffer is known UTF-8 or a scan finds no surrogate; lossy conversion replaces every surrogate byte sequence with U+FFFD.

## Dependencies

The module depends on `core::wtf8::{CodePoint, Wtf8}` and related iterators, raw UTF-8 encoding, hashing, formatting, `Cow`, `ToOwned`, `Box`, `TryReserveError`, `String`, `Vec`, and conditionally `Rc`/`Arc` for borrowed `Wtf8` conversions.

## Integration Points

This module is internal and unstable under `wtf8_internals`. It is used by allocation-backed OS string machinery on platforms that need WTF-8. The comments note it is also included into the `alloctests` crate with `#[path]` so the same code can be tested under an allocation test harness.

## Risks

Unsafe constructors and unchecked byte extension require callers to provide well-formed WTF-8. The `is_known_utf8` flag is conservative; false can mean either invalid UTF-8 or unknown validity, so conversion paths must rescan when needed. Boundary surrogate pairing must update bytes and flags consistently. Box/Rc/Arc conversions rely on `Wtf8` layout compatibility with `[u8]`.

## Test/Build Signals

Signals include `wtf8/tests.rs` coverage for code point conversion, UTF-16 round trips, surrogate boundary pairing, truncation boundaries, lossy conversion, display/debug formatting, wide encoding, ASCII case conversion, and known-UTF-8 flag behavior. Build signals include `alloc` compilation with and without `test`, `target_has_atomic = "ptr"`, and internal feature gates.
