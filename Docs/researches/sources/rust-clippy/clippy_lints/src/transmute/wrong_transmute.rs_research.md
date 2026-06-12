# Research: sources/rust-clippy/clippy_lints/src/transmute/wrong_transmute.rs

## Purpose
Implements `WRONG_TRANSMUTE`, warning on nonsensical transmutes from floats or chars to pointers.

## Important APIs/Data Structures
`check` compares source and target `Ty` kinds and emits a direct diagnostic.

## Control Flow
The function matches `(Float|Char) -> (Ref|RawPtr)` and lints; all other type pairs return false.

## Dependencies
Uses rustc type kind matching and `clippy_utils::diagnostics::span_lint`.

## Integration Points
Runs as a small guard in the transmute lint suite.

## Risks
Scope is intentionally narrow. It does not attempt to reason about integer bit patterns or other invalid pointer provenance patterns handled elsewhere.

## Test/Build Signals
UI tests should include float-to-pointer, char-to-pointer, and nearby non-linting transmutes. Build signal is stable rustc `ty::Float`, `ty::Char`, `ty::Ref`, and `ty::RawPtr` matching.
