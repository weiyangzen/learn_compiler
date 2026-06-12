# Research: sources/rust/src/tools/clippy/tests/ui/manual_ok_err.rs

## Purpose
This fixture tests Clippy recognition of `manual_ok_err` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::manual_ok_err`. Functions include `funcall`, `main`, `neg`, `no_lint`, `cf`, `issue14239`, `with_addr_of`, `from_fn`, plus 3 more. Types include structs `S`, `Container`, enums none, and traits none. Macros defined here: `test_expr`.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; conditional branches (`if` count 5); pattern matching (`match` count 20); iteration constructs (`for` 1, `while` 0, `loop` 0); macro invocations and macro-generated spans (2 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
uses only the Rust standard/prelude surface visible from the source and the Clippy UI harness.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
193 source lines; lint attributes mention `clippy::manual_ok_err`; no special compiletest directive beyond inline lint attributes.
