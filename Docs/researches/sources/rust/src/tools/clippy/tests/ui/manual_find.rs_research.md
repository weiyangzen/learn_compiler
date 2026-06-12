# Research: sources/rust/src/tools/clippy/tests/ui/manual_find.rs

## Purpose
This fixture tests Clippy recognition of `manual_find` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::manual_find`. Functions include `vec_string`, `tuple`, `condition`, `find_with_early_return`, `find_with_early_break`, `main`. Types include structs none, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; conditional branches (`if` count 5); iteration constructs (`for` 4, `while` 0, `loop` 0); macro invocations and macro-generated spans (1 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
uses only the Rust standard/prelude surface visible from the source and the Clippy UI harness.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
rustfix is intentionally disabled, so suggestions may overlap or be context-sensitive; macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
54 source lines; lint attributes mention `clippy::manual_find`; marked `//@no-rustfix`.
