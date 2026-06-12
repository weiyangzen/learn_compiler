# Research: sources/rust/tests/ui/iterators/vec-on-unimplemented.rs

## Purpose
This file is a focused Rust compiler UI test in the iterator UI test area. It exercises `vec-on-unimplemented` under implicit rustc UI harness behavior and records the expected compiler/runtime behavior from this single source file.

## Important APIs/Data Structures
- function `main`

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Notable exercised operations include collection/inference behavior. Expected-failure annotations appear on 1 representative error lines, so diagnostic positioning is part of the flow.

## Dependencies
- No external crate or module dependency is declared in this file; dependencies are the Rust standard/core/prelude facilities implied by the tested constructs.

## Integration Points
- Rust UI harness directives: `run-rustfix`.

## Risks
- Diagnostic wording, labels, suggestions, or span placement can drift when parser, type-checker, borrow-checker, or trait-solver behavior changes.

## Test/Build Signals
- No explicit pass/fail directive appears in the source; the default UI harness behavior applies.
- Representative expected errors: `//~^ ERROR no method named `map` found for struct `Vec<bool>` in the current scope`.
- Source size: 5 lines, 180 bytes; report generated from this file only.
