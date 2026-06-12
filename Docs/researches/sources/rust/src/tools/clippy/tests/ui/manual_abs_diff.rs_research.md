# Research: sources/rust/src/tools/clippy/tests/ui/manual_abs_diff.rs

## Purpose
This fixture tests Clippy recognition of `manual_abs_diff` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::manual_abs_diff`. Functions include `main`, `fixme`, `non_primitive_ty`, `sub`, `issue15254`. Types include structs `S`, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; conditional branches (`if` count 22); iteration constructs (`for` 1, `while` 0, `loop` 0). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `std::time::Duration`.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
the main risk is over-broad lint matching that changes expected diagnostics for negative examples.

## Test/Build Signals
125 source lines; lint attributes mention `clippy::manual_abs_diff`; no special compiletest directive beyond inline lint attributes.
