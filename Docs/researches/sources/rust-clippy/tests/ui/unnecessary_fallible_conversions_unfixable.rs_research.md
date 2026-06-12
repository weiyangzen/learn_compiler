# Research: sources/rust-clippy/tests/ui/unnecessary_fallible_conversions_unfixable.rs

## Purpose

This companion test covers `clippy::unnecessary_fallible_conversions` diagnostics whose suggestions are not rustfixable because of trait availability, macro spans, or retained `Result` values.

## Important APIs/Data Structures

Primary lint surface: `clippy::unnecessary_fallible_conversions`. Functions: `try_from`, `from`, `main`. Structs: `Foo`. Imports and extern crates include `proc_macros`.

## Control Flow

`main` drives the primary positive and negative examples; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 6 `//~` annotations.

## Dependencies

UI directives/features: `aux-build:proc_macros.rs`, `no-rustfix`. Code dependencies are local/std paths or listed extern crates: `proc_macros`. Auxiliary proc-macro crates are used only where the file declares them.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_fallible_conversions_unfixable.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe; proc-macro spans must be preserved so diagnostics do not target generated code incorrectly; the fixture explicitly disables rustfix, so suggestions may overlap or be intentionally non-machine-applicable; negative examples are as important as lint hits and guard against false positives.

## Test/Build Signals

Important signals: auxiliary crate build; rustfix disabled; 6 expected diagnostic annotations. Most common expected diagnostics: `use` (6). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
