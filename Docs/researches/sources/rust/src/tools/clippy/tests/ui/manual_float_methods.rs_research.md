# Research: sources/rust/src/tools/clippy/tests/ui/manual_float_methods.rs

## Purpose
This fixture tests Clippy recognition of `manual_float_methods` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::manual_is_finite`, `clippy::manual_is_infinite`, `clippy::needless_ifs`. Functions include `fn_test`, `fn_test_not_inf`, `main`. Types include structs none, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; conditional branches (`if` count 21); iteration constructs (`for` 1, `while` 0, `loop` 0); macro invocations and macro-generated spans (2 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `extern crate proc_macros`. depends on compiletest auxiliary crates named by `//@aux-build` directives.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
rustfix is intentionally disabled, so suggestions may overlap or be context-sensitive; auxiliary macro/proc-macro crates affect spans and expansion context; macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
68 source lines; lint attributes mention `clippy::manual_is_finite`, `clippy::manual_is_infinite`, `clippy::needless_ifs`; aux-build directives present; marked `//@no-rustfix`.
