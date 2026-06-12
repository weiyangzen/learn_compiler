# Research: sources/rust-clippy/tests/ui/unwrap_or.rs

## Purpose

This small UI test exercises `clippy::or_fun_call` on `unwrap_or` arguments that call functions eagerly and should use lazy alternatives.

## Important APIs/Data Structures

Primary lint surface: `clippy::or_fun_call`, `clippy::unnecessary_literal_unwrap`. Functions: `main`, `new_lines`.

## Control Flow

`main` drives the primary positive and negative examples. Expected diagnostics are encoded with 2 `//~` annotations.

## Dependencies

Dependencies are limited to the Rust standard library/prelude plus the Clippy UI harness.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unwrap_or.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

main risk is diagnostic span drift when Clippy or rustc changes HIR lowering, type inference, or formatting of suggestions.

## Test/Build Signals

Important signals: 2 expected diagnostic annotations. Most common expected diagnostics: `or_fun_call` (2). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
