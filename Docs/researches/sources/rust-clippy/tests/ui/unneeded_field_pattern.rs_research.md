# Research: sources/rust-clippy/tests/ui/unneeded_field_pattern.rs

## Purpose

This UI test covers `clippy::unneeded_field_pattern` for struct patterns that name fields unnecessarily instead of using shorthand or `..`.

## Important APIs/Data Structures

Primary lint surface: `clippy::unneeded_field_pattern`, `clippy::single_match`. Functions: `main`. Structs: `Foo`. Imports and extern crates include `proc_macros`.

## Control Flow

`main` drives the primary positive and negative examples; match expressions cover branch-sensitive diagnostics. Expected diagnostics are encoded with 2 `//~` annotations.

## Dependencies

UI directives/features: `aux-build:proc_macros.rs`. Code dependencies are local/std paths or listed extern crates: `proc_macros`. Auxiliary proc-macro crates are used only where the file declares them.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unneeded_field_pattern.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe; proc-macro spans must be preserved so diagnostics do not target generated code incorrectly.

## Test/Build Signals

Important signals: auxiliary crate build; 2 expected diagnostic annotations. Most common expected diagnostics: `unneeded_field_pattern` (2). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
