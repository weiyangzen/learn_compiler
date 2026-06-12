# Research: sources/rust-clippy/tests/ui/unseparated_prefix_literals.rs

## Purpose

This UI test covers `clippy::unseparated_literal_suffix`, checking integer and float suffixes without an underscore, macro expansion, and proc-macro generated spans.

## Important APIs/Data Structures

Primary lint surface: `clippy::unseparated_literal_suffix`. Functions: `main`. Structs: `Foo`. Macros: `lit_from_macro`. Imports and extern crates include `proc_macro_derive`.

## Control Flow

`main` drives the primary positive and negative examples; macros `lit_from_macro` create expansion-boundary cases. Expected diagnostics are encoded with 9 `//~` annotations.

## Dependencies

UI directives/features: `aux-build:proc_macro_derive.rs`. Code dependencies are local/std paths or listed extern crates: `proc_macro_derive`. Auxiliary proc-macro crates are used only where the file declares them.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unseparated_prefix_literals.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe; proc-macro spans must be preserved so diagnostics do not target generated code incorrectly.

## Test/Build Signals

Important signals: auxiliary crate build; 9 expected diagnostic annotations. Most common expected diagnostics: `unseparated_literal_suffix` (9). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
