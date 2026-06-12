# Research: sources/rust/src/tools/clippy/tests/ui/manual_saturating_arithmetic.rs

## Purpose
This fixture covers manual saturating arithmetic idioms around checked arithmetic plus min/max fallbacks, while also allowing legacy numeric constants used as sentinel values.

## Important APIs/Data Structures
Primary lint surface: `clippy::legacy_numeric_constants`. Functions include `main`, `issue15655`. Types include structs none, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions. The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
uses only the Rust standard/prelude surface visible from the source and the Clippy UI harness.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
the main risk is over-broad lint matching that changes expected diagnostics for negative examples.

## Test/Build Signals
85 source lines; lint attributes mention `clippy::legacy_numeric_constants`; no special compiletest directive beyond inline lint attributes.
