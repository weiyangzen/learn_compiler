# Research: sources/rust/tests/ui/generics/issue-80512-param-reordering-with-defaults.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for generic parameter parsing, defaults, inference, name resolution, and diagnostics.
- The filename `issue-80512-param-reordering-with-defaults.rs` narrows the scenario to `issue-80512-param-reordering-with-defaults`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- structs: `S`.

## Control flow
- The observable control/data-flow emphasis is generic arguments.
- With few or no named functions, the file relies on item parsing, crate attributes, or intentionally malformed constructs to exercise the compiler path.

## Dependencies
- no explicit external crate dependency; it primarily exercises the compiler and standard prelude available to UI tests.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 1 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Generic inference, implied bounds, and normalization behavior are solver-sensitive; changes can turn one diagnostic into a different obligation failure.

## Test/build signals
- inline expectations define 1 diagnostic marker(s), including `ERROR lifetime parameters must be declared prior to type and const parameters`.
- crate attributes observed: `crate_type = "lib"`.
