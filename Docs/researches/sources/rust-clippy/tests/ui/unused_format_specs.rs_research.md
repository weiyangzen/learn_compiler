# Research: sources/rust-clippy/tests/ui/unused_format_specs.rs

## Purpose

This UI test covers `clippy::unused_format_specs` for width and precision applied to `format_args!` values where formatting specifications do not affect output.

## Important APIs/Data Structures

Primary lint surface: `clippy::unused_format_specs`, `clippy::format_args`. Functions: `main`, `should_not_lint`, `should_lint_user`, `should_not_lint_user`. Macros: `format_args_from_macro`, `usr_println`.

## Control Flow

`main` drives the primary positive and negative examples; macros `format_args_from_macro`, `usr_println` create expansion-boundary cases. Expected diagnostics are encoded with 8 `//~` annotations.

## Dependencies

Dependencies are limited to the Rust standard library/prelude plus the Clippy UI harness.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unused_format_specs.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe.

## Test/Build Signals

Important signals: 8 expected diagnostic annotations. Most common expected diagnostics: `unused_format_specs` (8). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
