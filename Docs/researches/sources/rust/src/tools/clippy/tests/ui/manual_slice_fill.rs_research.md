# Research: sources/rust/src/tools/clippy/tests/ui/manual_slice_fill.rs

## Purpose
This fixture tests Clippy recognition of `manual_slice_fill` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::manual_slice_fill`, `clippy::needless_range_loop`, `clippy::useless_vec`. Functions include `num`, `should_lint`, `should_not_lint`, `issue_14192`, `issue14189`, `len`, `is_empty`, `index`, plus 1 more. Types include structs `NoClone`, `ZipList`, enums none, and traits none. Macros defined here: `assign_element`, `assign_element_2`.

## Control Flow
conditional branches (`if` count 1); iteration constructs (`for` 22, `while` 0, `loop` 4); macro invocations and macro-generated spans (8 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `std::ops::{Index, IndexMut}`.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
175 source lines; lint attributes mention `clippy::manual_slice_fill`, `clippy::needless_range_loop`, `clippy::useless_vec`; no special compiletest directive beyond inline lint attributes.
