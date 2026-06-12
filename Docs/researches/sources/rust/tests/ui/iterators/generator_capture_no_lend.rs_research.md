# Research: sources/rust/tests/ui/iterators/generator_capture_no_lend.rs

## Purpose
This file is a focused Rust compiler UI test in the iterator UI test area. It exercises `generator_capture_no_lend` under run-pass and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: This test creates an iterator that captures a reference and ensure that doesn't force the iterator to become lending..

## Important APIs/Data Structures
- function `main`
- Feature gates: `iter_macro`, `yield_expr`.
- Crate-level attributes/directives in code: `#![feature(iter_macro, yield_expr)]`.

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Notable exercised operations include runtime equality assertions, generator yield points, for-loop desugaring, iterator advancement. Successful compilation and execution, rather than emitted diagnostics, is the key flow signal.

## Dependencies
- `use std::iter::iter`

## Integration Points
- Rust UI harness directives: `run-pass`.

## Risks
- Feature-gated syntax or unstable library APIs can require updates when gates are renamed, stabilized, or removed.

## Test/Build Signals
- Harness mode/directives: `run-pass`.
- Source size: 30 lines, 667 bytes; report generated from this file only.
