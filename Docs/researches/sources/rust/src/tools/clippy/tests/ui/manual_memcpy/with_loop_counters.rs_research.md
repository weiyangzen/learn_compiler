# Research: sources/rust/src/tools/clippy/tests/ui/manual_memcpy/with_loop_counters.rs

## Purpose
This fixture checks `manual_memcpy` when range-loop copy patterns include separate source and destination loop counters, alongside `needless_range_loop` interactions.

## Important APIs/Data Structures
Primary lint surface: `clippy::identity_op`, `clippy::manual_memcpy`, `clippy::needless_range_loop`, `clippy::redundant_slicing`. Functions include `manual_copy_with_counters`, `main`. Types include structs none, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; conditional branches (`if` count 2); iteration constructs (`for` 12, `while` 0, `loop` 3). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
uses only the Rust standard/prelude surface visible from the source and the Clippy UI harness.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
the main risk is over-broad lint matching that changes expected diagnostics for negative examples.

## Test/Build Signals
111 source lines; lint attributes mention `clippy::identity_op`, `clippy::manual_memcpy`, `clippy::needless_range_loop`, `clippy::redundant_slicing`; no special compiletest directive beyond inline lint attributes.
