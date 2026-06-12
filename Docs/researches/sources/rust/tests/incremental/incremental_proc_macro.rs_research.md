# Research: sources/rust/tests/incremental/incremental_proc_macro.rs

## Purpose
FIXME(#62277): could be check-pass? This test makes sure that we still find the proc-macro registrar function when we compile proc-macros incrementally (see #47292).

## Important APIs/Data Structures
- `struct Foo`

## Control Flow
- Control flow is minimal; the fixture mainly depends on declarations, attributes, and revision-gated definitions.
- Revision-gated blocks, where present, create the before/after program states that populate and then reload the incremental cache.

## Dependencies
- external crate `incremental_proc_macro_aux`
- test directive `proc-macro: incremental_proc_macro_aux.rs`
- compiler `proc_macro` token API
- Standard library use is limited to the constructs needed by the regression, such as traits, macros, futures, intrinsics, allocation, formatting, or collection APIs.

## Integration Points
- Compiletest directives define revisions and build mode: `proc-macro: incremental_proc_macro_aux.rs`; `revisions: bpass1 bpass2`; `ignore-backends: gcc`.
- It participates in a multi-crate test through extern crate loading or `aux-build` metadata.

## Risks
- Proc-macro span construction and crate loading are central to the regression setup.
- Auxiliary crate metadata loading is behavior under test, not incidental scaffolding.

## Test/Build Signals
- directive `proc-macro: incremental_proc_macro_aux.rs`
- directive `revisions: bpass1 bpass2`
- directive `ignore-backends: gcc`

