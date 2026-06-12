# Research: sources/rust/src/tools/rust-analyzer/crates/edition/src/lib.rs

## Purpose
This file defines the Rust language edition enum used by rust-analyzer and code generation. It provides stable conversions, ordering helpers, parsing, and display.

## Important APIs/Data Structures
`Edition` is a `#[repr(u8)]` enum with consecutive variants `Edition2015`, `Edition2018`, `Edition2021`, and `Edition2024`. Associated constants are `DEFAULT`, `LATEST`, and `CURRENT`. Methods include `from_u32`, `at_least_2024`, `at_least_2021`, `at_least_2018`, `number`, and `iter`. `ParseEditionError` reports invalid string inputs.

## Control Flow
Callers parse strings with `FromStr`, format editions with `Display`, iterate all known editions with `iter`, or compare editions through derived ordering. `from_u32` panics on invalid discriminants, reflecting its use for trusted numeric encodings.

## Dependencies
The file depends only on `std::fmt`, `std::error::Error`, and `std::str::FromStr`.

## Integration Points
Other crates use edition values to parse source files, decide edition-gated syntax or semantics, and serialize/deserialize edition-like numeric data. The comment on discriminants notes syntax context code depends on consecutive values starting at zero.

## Risks
Adding a new edition requires updating constants, parsing, display, `number`, iteration, and any numeric encoding assumptions. `CURRENT` and `LATEST` both point to 2024 here; changing one without the other would alter default parsing behavior.

## Test/Build Signals
There are no local unit tests. `cargo check -p edition` validates compilation, while downstream parser and analyzer tests validate semantic use of edition values.
