# Research: sources/rust/src/tools/clippy/tests/ui/manual_assert_eq.rs

## Purpose
This fixture tests Clippy recognition of `manual_assert_eq` patterns: hand-written control flow, arithmetic, iterator, option/result, or collection code that should map to a clearer standard-library API, plus boundary cases where no suggestion should be emitted.

## Important APIs/Data Structures
Primary lint surface: `clippy::assertions_on_constants`, `clippy::eq_op`, `clippy::manual_assert_eq`, `clippy::manual_ignore_case_cmp`. Functions include `main`, `cmp_ptrs`, `eq`. Types include structs `NotDebug`, `NotDebug2`, `IsDebug`, enums none, and traits none. Macros defined here: none.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; iteration constructs (`for` 4, `while` 0, `loop` 0); macro invocations and macro-generated spans (33 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
depends on compiletest auxiliary crates named by `//@aux-build` directives.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
auxiliary macro/proc-macro crates affect spans and expansion context; macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
114 source lines; lint attributes mention `clippy::assertions_on_constants`, `clippy::eq_op`, `clippy::manual_assert_eq`, `clippy::manual_ignore_case_cmp`; aux-build directives present.
