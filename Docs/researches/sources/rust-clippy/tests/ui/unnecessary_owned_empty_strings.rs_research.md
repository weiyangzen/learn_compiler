# Research: sources/rust-clippy/tests/ui/unnecessary_owned_empty_strings.rs

## Purpose

This UI test covers unnecessary construction of owned empty `String` values where a string literal or default form is enough.

## Important APIs/Data Structures

Primary lint surface: `clippy::unnecessary_owned_empty_strings`, `clippy::ptr_arg`, `clippy::manual_string_new`. Functions: `ref_str_argument`, `ref_string_argument`, `main`.

## Control Flow

`main` drives the primary positive and negative examples. Expected diagnostics are encoded with 2 `//~` annotations.

## Dependencies

Dependencies are limited to the Rust standard library/prelude plus the Clippy UI harness.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_owned_empty_strings.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

negative examples are as important as lint hits and guard against false positives.

## Test/Build Signals

Important signals: 2 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_owned_empty_strings` (2). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
