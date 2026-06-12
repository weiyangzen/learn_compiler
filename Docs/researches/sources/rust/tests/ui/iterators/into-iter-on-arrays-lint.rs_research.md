# Research: sources/rust/tests/ui/iterators/into-iter-on-arrays-lint.rs

## Purpose
This file is a focused Rust compiler UI test in the iterator UI test area. It exercises `into-iter-on-arrays-lint` under edition:2015..2021, run-pass and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: Expressions that should trigger the lint.

## Important APIs/Data Structures
- function `main`

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Notable exercised operations include for-loop desugaring. Successful compilation and execution, rather than emitted diagnostics, is the key flow signal.

## Dependencies
- `edition:2015..2021`

## Integration Points
- Rust UI harness directives: `edition:2015..2021`; `run-pass`; `run-rustfix`; `rustfix-only-machine-applicable`.

## Risks
- Diagnostic wording, labels, suggestions, or span placement can drift when parser, type-checker, borrow-checker, or trait-solver behavior changes.
- Edition-specific resolution or method lookup changes can alter the expected behavior.

## Test/Build Signals
- Harness mode/directives: `edition:2015..2021`, `run-pass`.
- Representative expected warnings: `//~^ WARNING this method call resolves to `<&[T; N] as IntoIterator>::into_iter`` | `//~| WARNING this changes meaning`.
- Source size: 64 lines, 2462 bytes; report generated from this file only.
