# Research: sources/rust-clippy/tests/ui/unnecessary_join.rs

## Purpose

This UI test covers `clippy::unnecessary_join`, detecting joins with empty separators and guarding cases where joining is still semantically needed.

## Important APIs/Data Structures

Primary lint surface: `clippy::unnecessary_join`, `clippy::uninlined_format_args`, `clippy::useless_vec`. Functions: `main`.

## Control Flow

`main` drives the primary positive and negative examples. Expected diagnostics are encoded with 2 `//~` annotations.

## Dependencies

Dependencies are limited to the Rust standard library/prelude plus the Clippy UI harness.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_join.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

negative examples are as important as lint hits and guard against false positives.

## Test/Build Signals

Important signals: 2 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_join` (2). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
