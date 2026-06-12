# Research: sources/rust-clippy/tests/ui/unused_format_specs_width.rs

## Purpose

This companion fixture targets small-width format specifiers that have no effect for alternate integer, exponent, pointer, and precision formatting.

## Important APIs/Data Structures

Primary lint surface: `clippy::unused_format_specs`, `clippy::zero_ptr`, `clippy::manual_dangling_ptr`. Functions: `main`.

## Control Flow

`main` drives the primary positive and negative examples. Expected diagnostics are encoded with 18 `//~` annotations.

## Dependencies

UI directives/features: `no-rustfix`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unused_format_specs_width.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

the fixture explicitly disables rustfix, so suggestions may overlap or be intentionally non-machine-applicable.

## Test/Build Signals

Important signals: rustfix disabled; 18 expected diagnostic annotations. Most common expected diagnostics: `unused_format_specs` (18). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
