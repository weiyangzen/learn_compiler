# Research: sources/rust/src/tools/clippy/tests/ui/no_effect_return.rs

## Purpose

This is a Clippy UI test for `unused_unit` (`unused_unit` lint behavior). It creates focused Rust snippets whose diagnostics are checked by compiletest; the source contains 9 expected diagnostic annotations marking where the lint should or should not fire.

## Important APIs/Data Structures

Primary lint target(s): `unused_unit`. Functions and methods exercised: `a`, `b`, `c`, `d`, `e`, `f`, `g`, `h`, `i`, `j`. Local data types and modules: structs none; enums none; traits none; modules none. Notable method or associated-call surface: no method-heavy API surface. Macros appearing in the fixture include `println`, `vec`.

## Control Flow

the test is organized around `a`, `b`, `c`, `d`, `e`. The fixture combines positive cases marked with `//~` annotations and nearby negative cases that should compile without lint output. Control constructs present in the file include `return`, and the test relies on compiletest comparing 9 annotated diagnostic sites with Clippy output.

## Dependencies

Imports and extern crates: `use std::ops::ControlFlow`. Compiletest directives: `//@no-rustfix: overlapping suggestions`. Crate-level attributes configure `allow(clippy::unused_unit, dead_code, unused)`, `no_main`.

## Integration Points

The file integrates with Clippy's UI-test harness as a source fixture under `tests/ui`; diagnostics for `unused_unit` are validated against generated stderr and, where applicable, rustfix output. It uses the default UI-test edition unless overridden by directives. Auxiliary build integration is not required; rustfix policy is `//@no-rustfix: overlapping suggestions`.

## Risks

For `unused_unit`, the fixture intentionally includes cases where automated suggestions should be withheld or marked non-machine-applicable; macro expansion and source-span ownership can change whether Clippy should lint or suggest edits; async lowering can obscure the source shape that the lint is trying to report. The report should be read as test-surface documentation, not as a full implementation description of the lint pass.

## Test/Build Signals

Useful signals are successful compilation under Clippy's UI harness, stable diagnostic locations for 9 `//~` annotations, and unchanged stderr/fixed-output expectations. The file is a library/auxiliary-style fixture; directive coverage is `//@no-rustfix: overlapping suggestions`. Annotation-like diagnostic comments counted: 9.
