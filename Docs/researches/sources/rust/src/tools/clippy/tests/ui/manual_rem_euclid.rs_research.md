# Research: sources/rust/src/tools/clippy/tests/ui/manual_rem_euclid.rs

## Purpose
This fixture tests Clippy recognition of `manual_rem_euclid` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::let_with_type_underscore`, `clippy::manual_rem_euclid`. Functions include `main`, `rem_euclid_4`, `const_rem_euclid_4`, `msrv_1_37`, `msrv_1_38`, `msrv_1_51`, `msrv_1_52`. Types include structs none, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; conditional branches (`if` count 1); iteration constructs (`for` 2, `while` 0, `loop` 0); macro invocations and macro-generated spans (2 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `proc_macros::{external, inline_macros}`, `extern crate proc_macros`. depends on compiletest auxiliary crates named by `//@aux-build` directives. contains MSRV-gated expectations or version-named test functions.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
auxiliary macro/proc-macro crates affect spans and expansion context; MSRV-specific cases encode version-sensitive lint enablement; macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
90 source lines; lint attributes mention `clippy::let_with_type_underscore`, `clippy::manual_rem_euclid`; aux-build directives present.
