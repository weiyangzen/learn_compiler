# Research: sources/rust/tests/ui/generic-associated-types/shadowing.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for generic associated type parsing, well-formedness, normalization, bounds, and diagnostics.
- The filename `shadowing.rs` narrows the scenario to `shadowing`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `main`.
- traits: `Shadow`, `NoShadow`, `ShadowT`, `NoShadowT`.
- type aliases: `Bar`.

## Control flow
- The observable control/data-flow emphasis is `for` iteration, generic arguments.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- no explicit external crate dependency; it primarily exercises the compiler and standard prelude available to UI tests.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 4 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Generic inference, implied bounds, and normalization behavior are solver-sensitive; changes can turn one diagnostic into a different obligation failure.

## Test/build signals
- inline expectations define 4 diagnostic marker(s), including `ERROR lifetime name `'a` shadows a lifetime name that is already in scope`; `ERROR lifetime name `'a` shadows a lifetime name that is already in scope`; `ERROR the name `T` is already used`; `ERROR the name `T` is already used`.
