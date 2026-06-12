# Research: sources/rust/src/tools/clippy/tests/ui/manual_option_zip.rs

## Purpose
This fixture tests Clippy recognition of `manual_option_zip` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::bind_instead_of_map`, `clippy::manual_option_zip`. Functions include `main`, `should_lint`, `should_not_lint`, `get_option`, `map`, `and_then`, `issue16968`. Types include structs `NotOption`, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; iteration constructs (`for` 2, `while` 0, `loop` 0). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
uses only the Rust standard/prelude surface visible from the source and the Clippy UI harness.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
the main risk is over-broad lint matching that changes expected diagnostics for negative examples.

## Test/Build Signals
125 source lines; lint attributes mention `clippy::bind_instead_of_map`, `clippy::manual_option_zip`; no special compiletest directive beyond inline lint attributes.
