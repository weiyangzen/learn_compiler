# Research: sources/rust/src/tools/clippy/tests/ui/manual_map_option_2.rs

## Purpose
This fixture tests Clippy recognition of `manual_map_option_2` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::manual_map`, `clippy::toplevel_ref_arg`. Functions include `main`, `f`, `foo`, `bar`, `g`, `with_fn_ret`, `with_fn_ret_2`, `with_fn_ret_3`. Types include structs none, enums none, and traits `DummyTrait`. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; conditional branches (`if` count 6); pattern matching (`match` count 21); macro invocations and macro-generated spans (5 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
uses only the Rust standard/prelude surface visible from the source and the Clippy UI harness.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
173 source lines; lint attributes mention `clippy::manual_map`, `clippy::toplevel_ref_arg`; no special compiletest directive beyond inline lint attributes.
