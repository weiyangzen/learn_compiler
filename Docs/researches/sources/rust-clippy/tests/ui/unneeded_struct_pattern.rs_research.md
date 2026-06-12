# Research: sources/rust-clippy/tests/ui/unneeded_struct_pattern.rs

## Purpose

This UI test covers `clippy::unneeded_struct_pattern` for enum and struct-like patterns that can be simplified, including nested and macro-sensitive cases.

## Important APIs/Data Structures

Primary lint surface: `clippy::manual_unwrap_or_default`, `clippy::manual_unwrap_or`, `clippy::redundant_pattern_matching`, `clippy::unneeded_struct_pattern`. Functions: `noop`, `main`, `pat_in_fn_param_1`, `pat_in_fn_param_2`, `external_crate`. Enums: `Custom`, `Refutable`. Imports and extern crates include `non_exhaustive_enum`, `non_exhaustive_enum::*`, `ExtNonExhaustiveVariant::*`.

## Control Flow

`main` drives the primary positive and negative examples; match expressions cover branch-sensitive diagnostics. Expected diagnostics are encoded with 33 `//~` annotations.

## Dependencies

UI directives/features: `aux-build:non-exhaustive-enum.rs`. Code dependencies are local/std paths or listed extern crates: `non_exhaustive_enum`, `non_exhaustive_enum::*`, `ExtNonExhaustiveVariant::*`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unneeded_struct_pattern.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

the high number of expected diagnostics makes the file sensitive to diagnostic wording and span drift.

## Test/Build Signals

Important signals: auxiliary crate build; 33 expected diagnostic annotations. Most common expected diagnostics: `unneeded_struct_pattern` (33). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
