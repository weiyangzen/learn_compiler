# Research: sources/rust/src/tools/clippy/tests/ui/large_stack_arrays.rs

## Purpose
This fixture exercises `large_stack_arrays` detection on stack-allocated arrays, tuple/enum payloads, const-size expressions, procedural-macro spans, and move-through-macro cases.

## Important APIs/Data Structures
Primary lint surface: `clippy::large_enum_variant`, `clippy::large_stack_arrays`. Functions include `issue_10741`, `build`, `main`, `issue_12586`. Types include structs `S`, `Large`, enums `E`, and traits none. Macros defined here: `dummy`, `create_then_move`.

## Control Flow
`main` is the primary execution container for most lint trigger expressions; macro invocations and macro-generated spans (5 visible calls). The file arranges positive and negative examples so Clippy can compare lint-triggering expressions against allowed variants in the same crate.

## Dependencies
imports `extern crate proc_macros`. depends on compiletest auxiliary crates named by `//@aux-build` directives.

## Integration Points
The file is consumed by Clippy compiletest UI infrastructure through its path under `src/tools/clippy/tests/ui`. Inline `#![warn]`, `#![allow]`, feature gates, and `//@` directives define the expected diagnostic environment; matching `.stderr`/`.fixed` artifacts, when present in the wider suite, would be keyed by this source path.

## Risks
auxiliary macro/proc-macro crates affect spans and expansion context; macro expansion boundaries are part of expected diagnostics.

## Test/Build Signals
111 source lines; lint attributes mention `clippy::large_enum_variant`, `clippy::large_stack_arrays`; aux-build directives present.
