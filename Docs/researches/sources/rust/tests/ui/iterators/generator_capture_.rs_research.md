# Research: sources/rust/tests/ui/iterators/generator_capture_.rs

## Purpose
This file is a focused Rust compiler UI test in the iterator UI test area. It exercises `generator_capture_` under implicit rustc UI harness behavior and records the expected compiler/runtime behavior from this single source file. Local comments identify the scenario as: This test exercises lending behavior for iterator closures which is not yet supported..

## Important APIs/Data Structures
- function `main`
- Feature gates: `iter_macro`, `yield_expr`.
- Crate-level attributes/directives in code: `#![feature(iter_macro, yield_expr)]`.

## Control Flow
The harness enters `main` where present, then drives the local expressions, assertions, iterator steps, macro expansions, or type-checking scenario. Notable exercised operations include runtime equality assertions, generator yield points, for-loop desugaring, iterator advancement. Expected-failure annotations appear on 1 representative error lines, so diagnostic positioning is part of the flow.

## Dependencies
- `use std::iter::iter`

## Integration Points
- Integrated directly through the rustc UI test harness by path and filename; no additional local project integration is visible in the source.

## Risks
- Diagnostic wording, labels, suggestions, or span placement can drift when parser, type-checker, borrow-checker, or trait-solver behavior changes.
- Feature-gated syntax or unstable library APIs can require updates when gates are renamed, stabilized, or removed.

## Test/Build Signals
- No explicit pass/fail directive appears in the source; the default UI harness behavior applies.
- Representative expected errors: `let mut i = f(); //~ ERROR use of moved value: `f``.
- Source size: 26 lines, 691 bytes; report generated from this file only.
