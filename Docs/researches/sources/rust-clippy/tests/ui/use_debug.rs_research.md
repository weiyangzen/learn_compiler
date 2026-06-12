# Research: sources/rust-clippy/tests/ui/use_debug.rs

## Purpose

This UI test exercises `clippy::use_debug`, detecting `{:?}` formatting in user-facing output or `Display` implementations while allowing `Debug` implementations.

## Important APIs/Data Structures

Primary lint surface: `clippy::use_debug`. Functions: `fmt`, `fmt`, `main`, `issue15942`, `fmt`, `fmt`. Structs: `Foo`, `Bar`, `Baz`. Imports and extern crates include `std::fmt::{Debug, Display, Formatter, Result}`.

## Control Flow

`main` drives the primary positive and negative examples; impl blocks check method, trait, and associated-item contexts. Expected diagnostics are encoded with 3 `//~` annotations.

## Dependencies

Code dependencies are local/std paths or listed extern crates: `std::fmt::{Debug, Display, Formatter, Result}`.

## Integration Points

The file is consumed by Clippy's UI test harness as `sources/rust-clippy/tests/ui/use_debug.rs`. Inline `//~` comments bind expected diagnostics to nearby spans, crate-level `warn` or `deny` attributes enable the target lint, and any `//@` directives configure revisions, aux builds, rustfix behavior, or compile flags for this fixture only.

## Risks

main risk is diagnostic span drift when Clippy or rustc changes HIR lowering, type inference, or formatting of suggestions.

## Test/Build Signals

Important signals: 3 expected diagnostic annotations. Most common expected diagnostics: `use_debug` (3). A passing run means the fixture compiles or fails exactly as annotated and Clippy emits no extra diagnostics beyond the checked expectations.
