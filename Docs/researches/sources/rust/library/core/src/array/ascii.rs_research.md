# Research: sources/rust/library/core/src/array/ascii.rs

## Purpose
This file adds ASCII conversion helpers for fixed-size byte arrays `[u8; N]` under the unstable `ascii_char` feature.

## Important APIs/Data Structures
The impl block for `[u8; N]` defines `as_ascii(&self) -> Option<&[ascii::Char; N]>` and unsafe `as_ascii_unchecked(&self) -> &[ascii::Char; N]`. The target element type is `crate::ascii::Char`.

## Control Flow
`as_ascii` calls the existing `is_ascii` check on the byte array. If all bytes are ASCII, it returns the unchecked transmuted view; otherwise it returns `None`. `as_ascii_unchecked` casts the `[u8; N]` pointer to `[ascii::Char; N]` and dereferences it.

## Dependencies
It depends on `crate::ascii` and the validity invariant that `ascii::Char` can represent only bytes in `0..=127`.

## Integration Points
This extends array APIs used by const contexts and callers that want fixed-size ASCII character arrays without copying.

## Risks
`as_ascii_unchecked` is UB if any byte is outside ASCII range. The safe function depends on `is_ascii` being correct and on layout compatibility between `u8` and `ascii::Char`.

## Test/Build Signals
No local tests are present. Doctests demonstrate const use with `*b"0123456789abcdef".as_ascii().unwrap()`. Broader `ascii_char` tests should cover success, failure, and const evaluation.
