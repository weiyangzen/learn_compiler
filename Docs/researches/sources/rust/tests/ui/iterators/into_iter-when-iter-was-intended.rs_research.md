# Research: sources/rust/tests/ui/iterators/into_iter-when-iter-was-intended.rs

## Purpose
This file is a focused Rust compiler UI test in the iterator UI test area. It exercises `into_iter-when-iter-was-intended` under edition:2021 and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: Suggest using the right `IntoIterator` method. #68095 These don't have appropriate suggestions yet..

## Important APIs/Data Structures
- function `main`

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Expected-failure annotations appear on 2 representative error lines, so diagnostic positioning is part of the flow.

## Dependencies
- `edition:2021`

## Integration Points
- Rust UI harness directives: `run-rustfix`; `edition:2021`.

## Risks
- Diagnostic wording, labels, suggestions, or span placement can drift when parser, type-checker, borrow-checker, or trait-solver behavior changes.
- Edition-specific resolution or method lookup changes can alter the expected behavior.

## Test/Build Signals
- Harness mode/directives: `edition:2021`.
- Representative expected errors: `let _a = [0, 1, 2].iter().chain([3, 4, 5].into_iter()); //~ ERROR E0271` | `let _b = [0, 1, 2].into_iter().chain([3, 4, 5].iter()); //~ ERROR E0271`.
- Source size: 10 lines, 413 bytes; report generated from this file only.
