# Research: sources/rust-clippy/tests/ui/unnecessary_trailing_comma.rs

## Purpose

This UI test covers `clippy::unnecessary_trailing_comma` in function calls, generics, macros, and single-element syntactic forms where trailing commas are unwanted.

## Important APIs/Data Structures

Primary lint surface: `clippy::unnecessary_trailing_comma`. Functions: `main`, `simple`, `from_macro`. Macros: `from_macro`.

## Control Flow

`main` drives the primary positive and negative examples; macros `from_macro` create expansion-boundary cases. Expected diagnostics are encoded with 19 `//~` annotations.

## Dependencies

Dependencies are limited to the Rust standard library/prelude plus the Clippy UI harness.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_trailing_comma.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe.

## Test/Build Signals

Important signals: 19 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_trailing_comma` (19). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
