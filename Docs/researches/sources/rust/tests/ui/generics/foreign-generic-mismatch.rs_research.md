# Research: sources/rust/tests/ui/generics/foreign-generic-mismatch.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for generic parameter parsing, defaults, inference, name resolution, and diagnostics.
- The filename `foreign-generic-mismatch.rs` narrows the scenario to `foreign-generic-mismatch`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `main`.

## Control flow
- The observable control/data-flow emphasis is `extern` blocks, generic arguments.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- auxiliary crates/directives: `aux-build: foreign-generic-mismatch.rs`.
- extern crates: `foreign_generic_mismatch`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- The auxiliary build directive means this file is coupled to a sibling crate and should be considered with that crate when updating symbols or ABIs.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 2 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Target ABI, symbol, or codegen assumptions may vary across platforms, so compile flags and ignore directives should be preserved carefully.
- Generic inference, implied bounds, and normalization behavior are solver-sensitive; changes can turn one diagnostic into a different obligation failure.

## Test/build signals
- harness directives include `aux-build: foreign-generic-mismatch.rs`.
- inline expectations define 2 diagnostic marker(s), including `ERROR function takes 2 generic arguments but 1 generic argument was supplied`; `ERROR function takes 1 lifetime argument but 2 lifetime arguments were supplied`.
