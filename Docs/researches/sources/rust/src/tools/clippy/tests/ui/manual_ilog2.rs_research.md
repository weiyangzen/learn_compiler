# Research: sources/rust/src/tools/clippy/tests/ui/manual_ilog2.rs

## Purpose
This fixture tests Clippy recognition of `manual_ilog2` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::manual_ilog2`, `clippy::unnecessary_operation`. Functions include `foo`, `wrongly_unmangled_macros`. Types include structs `S`, enums none, and traits none. Macros defined here: `two`, `thirty_one`, `access`.

## Control Flow
macro invocations and macro-generated spans (6 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `proc_macros::{external, with_span}`. depends on compiletest auxiliary crates named by `//@aux-build` directives.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
auxiliary macro/proc-macro crates affect spans and expansion context; macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
49 source lines; lint attributes mention `clippy::manual_ilog2`, `clippy::unnecessary_operation`; aux-build directives present.
