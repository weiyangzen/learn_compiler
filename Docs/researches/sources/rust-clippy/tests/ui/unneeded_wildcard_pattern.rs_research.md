# Research: sources/rust-clippy/tests/ui/unneeded_wildcard_pattern.rs

## Purpose

This UI test targets `clippy::unneeded_wildcard_pattern` for match arms where explicit alternatives make wildcard patterns redundant or misleading.

## Important APIs/Data Structures

Primary lint surface: `clippy::unneeded_wildcard_pattern`, `clippy::needless_ifs`. Functions: `main`. Structs: `S`, `Struct4`. Imports and extern crates include `proc_macros`.

## Control Flow

`main` drives the primary positive and negative examples. Expected diagnostics are encoded with 18 `//~` annotations.

## Dependencies

UI directives/features: `aux-build:proc_macros.rs`, `[feature(stmt_expr_attributes)`. Code dependencies are local/std paths or listed extern crates: `proc_macros`. Auxiliary proc-macro crates are used only where the file declares them.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unneeded_wildcard_pattern.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe; proc-macro spans must be preserved so diagnostics do not target generated code incorrectly.

## Test/Build Signals

Important signals: auxiliary crate build; 18 expected diagnostic annotations. Most common expected diagnostics: `unneeded_wildcard_pattern` (18). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
