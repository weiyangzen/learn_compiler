# Research: sources/rust/src/tools/clippy/clippy_lints/src/transmute/wrong_transmute.rs

## Purpose
Flags obviously wrong transmutes from floating-point or `char` values into references or raw pointers.

## Important APIs/Data Structures
The API is `check(cx, e, from_ty, to_ty) -> bool`. It matches rustc `TyKind` variants for source and destination types.

## Control Flow
The function pattern-matches `(Float | Char, Ref | RawPtr)` and emits `WRONG_TRANSMUTE`; all other type pairs return `false`.

## Dependencies
Uses `span_lint`, rustc type kinds, HIR expression spans, and the parent transmute lint declaration.

## Integration Points
Runs as a narrow subcheck in the transmute lint family after the caller computes both types.

## Risks
The check is intentionally small and may not catch other semantically wrong transmutes. Its simplicity reduces false-positive risk.

## Test/Build Signals
Tests should include float-to-pointer, char-to-reference, raw-pointer destinations, and nearby non-linting cases such as integer-to-pointer handled elsewhere.
