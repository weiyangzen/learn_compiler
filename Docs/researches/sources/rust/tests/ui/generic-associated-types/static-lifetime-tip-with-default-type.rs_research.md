# Research: sources/rust/tests/ui/generic-associated-types/static-lifetime-tip-with-default-type.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for generic associated type parsing, well-formedness, normalization, bounds, and diagnostics.
- The filename `static-lifetime-tip-with-default-type.rs` narrows the scenario to `static-lifetime-tip-with-default-type`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `main`.
- structs: `Foo`, `Bar`, `Boo`, `Far`, `S`.

## Control flow
- The observable control/data-flow emphasis is generic arguments.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- no explicit external crate dependency; it primarily exercises the compiler and standard prelude available to UI tests.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 8 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Generic inference, implied bounds, and normalization behavior are solver-sensitive; changes can turn one diagnostic into a different obligation failure.

## Test/build signals
- harness directives include `error-pattern: r#T: 'static`; `error-pattern: r#K: 'static`; `error-pattern: T: 'static=`.
- inline expectations define 8 diagnostic marker(s), including `ERROR: the parameter type `T` may not live long enough`; `ERROR: the parameter type `K` may not live long enough`; `ERROR: the parameter type `T` may not live long enough`; `ERROR: the parameter type `K` may not live long enough`; `ERROR: the parameter type `T` may not live long enough`; `ERROR: the parameter type `T` may not live long enough`.
