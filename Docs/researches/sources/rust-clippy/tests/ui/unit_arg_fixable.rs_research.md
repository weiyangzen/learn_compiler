# Research: sources/rust-clippy/tests/ui/unit_arg_fixable.rs

## Purpose

This UI test isolates rustfix-friendly `clippy::unit_arg` cases where unit expressions can be moved out before function calls without overlapping suggestions.

## Important APIs/Data Structures

Primary lint surface: `clippy::unit_arg`, `clippy::no_effect`, `clippy::uninlined_format_args`. Functions: `foo`, `foo3`, `bad`, `taking_two_units`, `taking_three_units`, `main`, `issue14857`, `some_other_fn`, and 1 more. Macros: `another_mac`, `mac`. Imports and extern crates include `std::fmt::Debug`.

## Control Flow

`main` drives the primary positive and negative examples; macros `another_mac`, `mac` create expansion-boundary cases. Expected diagnostics are encoded with 10 `//~` annotations.

## Dependencies

Code dependencies are local/std paths or listed extern crates: `std::fmt::Debug`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unit_arg_fixable.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe.

## Test/Build Signals

Important signals: 10 expected diagnostic annotations. Most common expected diagnostics: `unit_arg` (10). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
