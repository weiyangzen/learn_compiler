# Research: sources/rust/src/tools/clippy/tests/ui/len_without_is_empty_expect.rs

## Purpose
This fixture ensures lint expectation handling works when `len_without_is_empty` is allowed globally but expected on a specific impl.

## Important APIs/Data Structures
Primary lint surface: `clippy::len_without_is_empty`. Functions include `len`, `is_empty`, `main`. Types include structs `Empty`, `Empty2`, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; conditional branches (`if` count 2). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
uses only the Rust standard/prelude surface visible from the source and the Clippy UI harness.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
the main risk is over-broad lint matching that changes expected diagnostics for negative examples.

## Test/Build Signals
27 source lines; lint attributes mention `clippy::len_without_is_empty`; no special compiletest directive beyond inline lint attributes.
