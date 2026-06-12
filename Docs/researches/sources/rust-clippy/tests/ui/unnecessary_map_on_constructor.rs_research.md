# Research: sources/rust-clippy/tests/ui/unnecessary_map_on_constructor.rs

## Purpose

This UI test covers `clippy::unnecessary_map_on_constructor` for `Some`, `Ok`, and `Err` constructors followed immediately by `map`, `map_err`, or equivalent no-op wrapping.

## Important APIs/Data Structures

Primary lint surface: `clippy::unnecessary_map_on_constructor`. Functions: `fun`, `notfun`, `main`. Structs: `SimpleError`. Macros: `expands_to_fun`. Imports and extern crates include `std::ffi::OsStr`.

## Control Flow

`main` drives the primary positive and negative examples; macros `expands_to_fun` create expansion-boundary cases. Expected diagnostics are encoded with 8 `//~` annotations.

## Dependencies

Code dependencies are local/std paths or listed extern crates: `std::ffi::OsStr`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/unnecessary_map_on_constructor.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

macro expansion and span ownership can change whether diagnostics are expected or rustfix-safe; negative examples are as important as lint hits and guard against false positives.

## Test/Build Signals

Important signals: 8 expected diagnostic annotations. Most common expected diagnostics: `unnecessary_map_on_constructor` (8). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
