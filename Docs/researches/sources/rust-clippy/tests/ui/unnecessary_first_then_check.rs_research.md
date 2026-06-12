# Research: sources/rust-clippy/tests/ui/unnecessary_first_then_check.rs

## Purpose

This UI test covers `clippy::unnecessary_first_then_check` for arrays, vectors, nested indexing, and slice fields where `first().is_some()` or `is_none()` maps to emptiness checks.

## Important APIs/Data Structures

Primary lint surface: `clippy::unnecessary_first_then_check`, `clippy::useless_vec`, `clippy::const_is_empty`. Functions: `main`. Structs: `Foo`.

## Control Flow

`main` drives the primary positive and negative examples. Expected diagnostics are encoded with 7 `//~` annotations.

## Dependencies

Dependencies are limited to the Rust standard library/prelude plus the Clippy UI harness.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_first_then_check.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

main risk is diagnostic span drift when Clippy or rustc changes HIR lowering, type inference, or formatting of suggestions.

## Test/Build Signals

Important signals: 7 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_first_then_check` (7). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
