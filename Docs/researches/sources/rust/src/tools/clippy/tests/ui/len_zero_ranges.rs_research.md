# Research: sources/rust/src/tools/clippy/tests/ui/len_zero_ranges.rs

## Purpose
This fixture checks that range and range-inclusive length comparisons can suggest `is_empty` once range `is_empty` support is available.

## Important APIs/Data Structures
Primary lint surface: `clippy::len_zero`. Functions include `suggestion_is_fine_range`, `suggestion_is_fine_range_inclusive`, `main`. Types include structs none, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions. The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
uses only the Rust standard/prelude surface visible from the source and the Clippy UI harness.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
the main risk is over-broad lint matching that changes expected diagnostics for negative examples.

## Test/Build Signals
17 source lines; lint attributes mention `clippy::len_zero`; no special compiletest directive beyond inline lint attributes.
