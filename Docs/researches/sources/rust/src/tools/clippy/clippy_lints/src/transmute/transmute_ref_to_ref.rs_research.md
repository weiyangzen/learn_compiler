# Research: sources/rust/src/tools/clippy/clippy_lints/src/transmute/transmute_ref_to_ref.rs

## Purpose
Implements checks for `TRANSMUTE_BYTES_TO_STR` and reference-to-reference cases of `TRANSMUTE_PTR_TO_PTR`.

## Important APIs/Data Structures
The helper receives source/destination reference types, original argument expression, and const-context flag. It builds argument suggestions lazily with source context.

## Control Flow
For `&[u8]` or `&mut [u8]` to `&str`/`&mut str`, it suggests `str::from_utf8(_).unwrap()` outside const contexts and `from_utf8_unchecked` variants in const contexts. For other ref-to-ref transmutes with different erased/anonymized regions outside const contexts, it suggests casting through raw pointers and dereferencing.

## Dependencies
Uses rustc reference/slice/string type inspection, region erasure, Clippy `std_or_core`, suggestion helpers, and parent lint declarations.

## Integration Points
Called from the transmute dispatcher after missing annotations. It handles byte-slice string safety before the more general reference pointer-cast suggestion.

## Risks
`from_utf8(...).unwrap()` changes behavior by validating and panicking on invalid UTF-8; applicability is `MaybeIncorrect`. Ref-to-ref suggestions are suppressed in const contexts due to raw pointer deref stability/const limitations.

## Test/Build Signals
Tests should cover byte slice to str, mutable byte slice to mutable str, const contexts, general ref-to-ref transmutes, identical reference types, region-only differences, and `std`/`core` crate selection.
