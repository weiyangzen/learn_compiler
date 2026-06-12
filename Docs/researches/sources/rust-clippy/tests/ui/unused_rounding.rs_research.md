# Research: sources/rust-clippy/tests/ui/unused_rounding.rs

## Purpose

This UI test covers `clippy::unused_rounding` for rounding methods on float literals whose fractional part makes the operation a no-op.

## Important APIs/Data Structures

Primary lint surface: `clippy::unused_rounding`. Functions: `main`.

## Control Flow

`main` drives the primary positive and negative examples. Expected diagnostics are encoded with 5 `//~` annotations.

## Dependencies

Dependencies are limited to the Rust standard library/prelude plus the Clippy UI harness.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unused_rounding.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

main risk is diagnostic span drift when Clippy or rustc changes HIR lowering, type inference, or formatting of suggestions.

## Test/Build Signals

Important signals: 5 expected diagnostic annotations. Most common expected diagnostics: `unused_rounding` (5). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
