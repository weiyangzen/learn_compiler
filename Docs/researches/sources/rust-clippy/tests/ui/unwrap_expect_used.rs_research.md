# Research: sources/rust-clippy/tests/ui/unwrap_expect_used.rs

## Purpose

This UI test covers `clippy::unwrap_used` and `clippy::expect_used` for `Option`, `Result`, never-type results, custom extension traits, and methods that should not be confused with standard unwraps.

## Important APIs/Data Structures

Primary lint surface: `clippy::unwrap_used`, `clippy::expect_used`, `clippy::unnecessary_literal_unwrap`. Functions: `unwrap_err`, `expect_err`, `unwrap_err`, `expect_err`, `main`, `test`, `issue16484`. Traits: `OptionExt`. Macros: `open`. Modules: `with_expansion`. Imports and extern crates include `std::convert::Infallible`, `std::io::Read`.

## Control Flow

`main` drives the primary positive and negative examples; modules such as `with_expansion` isolate issue regressions and non-lint cases; macros `open` create expansion-boundary cases. Expected diagnostics are encoded with 16 `//~` annotations.

## Dependencies

UI directives/features: `[feature(never_type)`. Code dependencies are local/std paths or listed extern crates: `std::convert::Infallible`, `std::io::Read`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unwrap_expect_used.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe.

## Test/Build Signals

Important signals: 16 expected diagnostic annotations. Most common expected diagnostics: `unwrap_used` (8), `expect_used` (8). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
