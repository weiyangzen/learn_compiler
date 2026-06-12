# Research: sources/rust/src/tools/clippy/tests/ui/manual_inspect.rs

## Purpose
This fixture tests Clippy recognition of `manual_inspect` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::manual_inspect`, `clippy::no_effect`, `clippy::op_ref`, `clippy::uninlined_format_args`. Functions include `main`, `map`, `map_err`, `layout_check`. Types include structs `Foo`, `Cell2`, `S`, enums none, and traits none. Macros defined here: `maybe_ret`.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; conditional branches (`if` count 13); macro invocations and macro-generated spans (21 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `core::cell::Cell`.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
207 source lines; lint attributes mention `clippy::manual_inspect`, `clippy::no_effect`, `clippy::op_ref`, `clippy::uninlined_format_args`; no special compiletest directive beyond inline lint attributes.
