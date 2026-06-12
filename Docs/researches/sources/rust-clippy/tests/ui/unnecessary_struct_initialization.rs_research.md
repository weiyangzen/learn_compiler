# Research: sources/rust-clippy/tests/ui/unnecessary_struct_initialization.rs

## Purpose

This UI test covers `clippy::unnecessary_struct_initialization` for struct update syntax and explicit field initialization that can be simplified.

## Important APIs/Data Structures

Primary lint surface: `clippy::non_canonical_clone_impl`, `clippy::unnecessary_struct_initialization`. Functions: `clone`, `clone`, `main`, `references`, `shorthand`. Structs: `S`, `T`, `U`, `V`, `W`, `S1`.

## Control Flow

`main` drives the primary positive and negative examples; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 11 `//~` annotations.

## Dependencies

Dependencies are limited to the Rust standard library/prelude plus the Clippy UI harness.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_struct_initialization.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

unsafe code and raw pointers make automatic suggestions higher risk; negative examples are as important as lint hits and guard against false positives.

## Test/Build Signals

Important signals: 11 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_struct_initialization` (11). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
