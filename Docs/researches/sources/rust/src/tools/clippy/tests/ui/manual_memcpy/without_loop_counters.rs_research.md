# Research: sources/rust/src/tools/clippy/tests/ui/manual_memcpy/without_loop_counters.rs

## Purpose
This fixture checks `manual_memcpy` and `manual_slice_fill` when direct index-based loops copy, clone, or fill slices without explicit loop-counter variables.

## Important APIs/Data Structures
Primary lint surface: `clippy::assigning_clones`, `clippy::manual_memcpy`, `clippy::manual_slice_fill`, `clippy::needless_range_loop`, `clippy::redundant_slicing`, `clippy::useless_vec`. Functions include `manual_copy`, `index`, `manual_clone`, `main`. Types include structs `DummyStruct`, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; conditional branches (`if` count 1); iteration constructs (`for` 38, `while` 0, `loop` 1). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
uses only the Rust standard/prelude surface visible from the source and the Clippy UI harness.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
the main risk is over-broad lint matching that changes expected diagnostics for negative examples.

## Test/Build Signals
247 source lines; lint attributes mention `clippy::assigning_clones`, `clippy::manual_memcpy`, `clippy::manual_slice_fill`, `clippy::needless_range_loop`, `clippy::redundant_slicing`, `clippy::useless_vec`; no special compiletest directive beyond inline lint attributes.
