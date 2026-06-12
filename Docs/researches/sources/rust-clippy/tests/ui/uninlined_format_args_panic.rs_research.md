# Research: sources/rust-clippy/tests/ui/uninlined_format_args_panic.rs

## Purpose

This revisioned UI test validates edition-sensitive `clippy::uninlined_format_args` diagnostics for `panic!` and ordinary formatting macros in Rust 2018, 2021, and 2024 modes.

## Important APIs/Data Structures

Primary lint surface: `clippy::uninlined_format_args`, `clippy::literal_string_with_formatting_args`. Functions: `main`.

## Control Flow

`main` drives the primary positive and negative examples. Expected diagnostics are encoded with 17 `//~` annotations.

## Dependencies

UI directives/features: `revisions: edition2018 edition2021 edition2024`, `[edition2018] edition:2018`, `[edition2021] edition:2021`, `[edition2024] edition:2024`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/uninlined_format_args_panic.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe; revision-specific edition behavior can change parsing, macro semantics, or panic formatting.

## Test/Build Signals

Important signals: revision matrix; edition-specific compile modes; 17 expected diagnostic annotations. Most common expected diagnostics: `uninlined_format_args` (17). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
