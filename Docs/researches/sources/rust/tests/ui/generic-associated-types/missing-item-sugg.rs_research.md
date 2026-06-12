# Research: sources/rust/tests/ui/generic-associated-types/missing-item-sugg.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for generic associated type parsing, well-formedness, normalization, bounds, and diagnostics.
- The filename `missing-item-sugg.rs` narrows the scenario to `missing-item-sugg`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `main`.
- structs: `Local`.

## Control flow
- The observable control/data-flow emphasis is `for` iteration, `extern` blocks, generic arguments, `where` clauses.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- auxiliary crates/directives: `aux-build:missing-item-sugg.rs`.
- extern crates: `missing_item_sugg`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- The auxiliary build directive means this file is coupled to a sibling crate and should be considered with that crate when updating symbols or ABIs.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 2 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Generic inference, implied bounds, and normalization behavior are solver-sensitive; changes can turn one diagnostic into a different obligation failure.

## Test/build signals
- harness directives include `aux-build:missing-item-sugg.rs`.
- inline expectations define 2 diagnostic marker(s), including `ERROR not all trait items implemented, missing: `Gat``; `HELP implement the missing item: `type Gat<T> = /* Type */ where T: std::fmt::Display;``.
