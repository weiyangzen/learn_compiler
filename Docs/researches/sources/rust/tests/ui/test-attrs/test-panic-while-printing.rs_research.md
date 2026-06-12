# Research: sources/rust/tests/ui/test-attrs/test-panic-while-printing.rs

## Purpose
This source is a runtime pass coverage case for test harness attributes, centered on `test-panic-while-printing` and the libtest/custom-test-framework lowering path.

## Important APIs/Data Structures
- declared items include `struct A`, `impl Display`, `fn fmt`, `fn main`.
- notable attributes: `#[test]`.
- imports/crates: `use std::fmt;`, `use std::fmt::{Display, Formatter};`.

## Control Flow
- execution enters through `main`, which drives the minimal scenario rather than application logic annotated tests include `main`.

## Dependencies
- harness directives: `compile-flags:--test`; `needs-unwind`; `ignore-backends: gcc`.
- source imports/crates: `use std::fmt;`; `use std::fmt::{Display, Formatter};`.

## Integration Points
- This report should be read as a leaf UI test tied to the libtest/custom-test-framework lowering path. It integrates through compiletest directives, in-source expected diagnostics, and any auxiliary crates named by the source rather than through a reusable library API.
- Integration with libtest or custom test framework expansion is central; changes to test discovery, filtering, panic handling, or listing output are visible here.

## Risks
- the main risk is accidental broadening or narrowing of the compiler behavior that the small UI case isolates.

## Test/Build Signals
- UI directives/signals: `compile-flags:--test`; `run-pass`; `needs-unwind`; `ignore-backends: gcc`.
- No in-source expected-error annotations were found; success is inferred from pass/build directives or absence of diagnostics.
- Source size: 25 line(s); this report was generated from the listed source file only.
