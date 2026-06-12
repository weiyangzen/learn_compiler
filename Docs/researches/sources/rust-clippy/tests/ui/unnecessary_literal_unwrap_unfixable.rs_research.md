# Research: sources/rust-clippy/tests/ui/unnecessary_literal_unwrap_unfixable.rs

## Purpose

This companion fixture covers unfixable literal unwrap diagnostics involving formatting, macros, type inference, comments, or source forms where rustfix should not rewrite automatically.

## Important APIs/Data Structures

Primary lint surface: `clippy::unnecessary_literal_unwrap`, `clippy::unnecessary_lazy_evaluations`, `clippy::let_unit_value`. Functions: `unwrap_option_some`, `unwrap_option_some_context`, `unwrap_option_none`, `unwrap_result_ok`, `unwrap_result_ok_context`, `unwrap_result_err`, `unwrap_result_err_context`, `unwrap_methods_option`, and 4 more.

## Control Flow

`main` drives the primary positive and negative examples. Expected diagnostics are encoded with 52 `//~` annotations.

## Dependencies

UI directives/features: `no-rustfix`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_literal_unwrap_unfixable.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

the fixture explicitly disables rustfix, so suggestions may overlap or be intentionally non-machine-applicable; the high number of expected diagnostics makes the file sensitive to diagnostic wording and span drift.

## Test/Build Signals

Important signals: rustfix disabled; 52 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_literal_unwrap` (52). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
