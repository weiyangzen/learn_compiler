# Research: sources/rust/src/tools/clippy/tests/ui/literals.rs

## Purpose
This fixture aggregates literal style lints for separated suffixes, unseparated suffixes, zero-prefixed numbers, and mixed-case hex notation.

## Important APIs/Data Structures
Primary lint surface: `clippy::mixed_case_hex_literals`, `clippy::separated_literal_suffix`, `clippy::unseparated_literal_suffix`, `clippy::zero_prefixed_literal`. Functions include `main`, `issue9651`. Types include structs none, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions. The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
uses only the Rust standard/prelude surface visible from the source and the Clippy UI harness.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
rustfix is intentionally disabled, so suggestions may overlap or be context-sensitive.

## Test/Build Signals
87 source lines; lint attributes mention `clippy::mixed_case_hex_literals`, `clippy::separated_literal_suffix`, `clippy::unseparated_literal_suffix`, `clippy::zero_prefixed_literal`; marked `//@no-rustfix`.
