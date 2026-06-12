# Research: sources/rust-clippy/clippy_lints/src/transmute/transmute_ref_to_ref.rs

## Purpose
Implements helpers for `TRANSMUTE_BYTES_TO_STR` and reference-to-reference cases of `TRANSMUTE_PTR_TO_PTR`. It replaces reference transmutes with safer string conversions or explicit pointer casts/dereferences.

## Important APIs/Data Structures
The exported `check` receives source/destination types, the argument expression, and whether the code is in a const context. It builds argument suggestions through `Sugg::hir_with_context`.

## Control Flow
If both endpoints are references and the source is `&[u8]`/`&mut [u8]` while the destination is `&str`/`&mut str`, it emits `TRANSMUTE_BYTES_TO_STR`, suggesting `str::from_utf8(_).unwrap()` outside const contexts and `from_utf8_unchecked` in const contexts. Otherwise, if the erased/anonymized reference types differ and the code is not const, it emits `TRANSMUTE_PTR_TO_PTR` and suggests casting through raw pointers followed by reference reconstruction.

## Dependencies
It depends on rustc reference/slice/string type checks, mutability, region erasure, `std_or_core`, const-context information from the parent pass, and suggestion builders.

## Integration Points
The helper is part of the parent transmute dispatch before raw pointer pointer checks. It shares the `TRANSMUTE_PTR_TO_PTR` lint id for reference-to-reference transmutes because the replacement route is pointer casting.

## Risks
`from_utf8(...).unwrap()` changes behavior by validating UTF-8 and panicking on invalid input, while unchecked conversion preserves unsafe assumptions. Reference-to-reference pointer casts are inherently unsafe-sensitive and suggestions have unspecified applicability.

## Test/Build Signals
No inline tests are present. UI tests should cover immutable/mutable byte-slice-to-str, const and non-const contexts, same reference type suppression, region-only differences, raw pointer cast suggestions, and `std`/`core` availability.
