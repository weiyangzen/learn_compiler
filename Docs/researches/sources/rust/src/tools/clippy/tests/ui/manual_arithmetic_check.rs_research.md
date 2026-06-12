# Research: sources/rust/src/tools/clippy/tests/ui/manual_arithmetic_check.rs

## Purpose
This fixture tests Clippy recognition of `manual_arithmetic_check` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::if_same_then_else`, `clippy::implicit_saturating_sub`, `clippy::inverted_saturating_sub`. Functions include `main`. Types include structs none, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; conditional branches (`if` count 6). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
uses only the Rust standard/prelude surface visible from the source and the Clippy UI harness.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
the main risk is over-broad lint matching that changes expected diagnostics for negative examples.

## Test/Build Signals
26 source lines; lint attributes mention `clippy::if_same_then_else`, `clippy::implicit_saturating_sub`, `clippy::inverted_saturating_sub`; no special compiletest directive beyond inline lint attributes.
