# Research: sources/rust/tests/ui/iterators/iterator-does-not-need-into-iter.rs

## Purpose
This file is a focused Rust compiler UI test in the iterator UI test area. It exercises `iterator-does-not-need-into-iter` under implicit rustc UI harness behavior and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: ! regression test for #127511: don't suggest `.into_iter()` on iterators.

## Important APIs/Data Structures
- function `foo`
- function `get_iter`
- function `main`
- trait `Missing`
- trait `HasMethod`
- impl `HasMethod for T`
- impl `Iterator`

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Notable exercised operations include for-loop desugaring. Expected-failure annotations appear on 1 representative error lines, so diagnostic positioning is part of the flow.

## Dependencies
- No external crate or module dependency is declared in this file; dependencies are the Rust standard/core/prelude facilities implied by the tested constructs.

## Integration Points
- Integrated directly through the rustc UI test harness by path and filename; no additional local project integration is visible in the source.

## Risks
- Diagnostic wording, labels, suggestions, or span placement can drift when parser, type-checker, borrow-checker, or trait-solver behavior changes.

## Test/Build Signals
- No explicit pass/fail directive appears in the source; the default UI harness behavior applies.
- Representative expected errors: `//~^ ERROR the method `foo` exists for opaque type `impl Iterator`, but its trait bounds were not satisfied [E0599]`.
- Source size: 18 lines, 417 bytes; report generated from this file only.
