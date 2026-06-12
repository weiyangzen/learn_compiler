# Research: sources/rust/tests/ui/generics/issue-61631-default-type-param-cannot-reference-self.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for generic parameter parsing, defaults, inference, name resolution, and diagnostics.
- The filename `issue-61631-default-type-param-cannot-reference-self.rs` narrows the scenario to `issue-61631-default-type-param-cannot-reference-self`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `demo_usages`.
- structs: `Snobound`, `Ssized`.
- enums: `Enobound`, `Esized`.

## Control flow
- The observable control/data-flow emphasis is `for` iteration, generic arguments.
- The named functions form the callable surface used by the compiler test; type checking and lowering of their signatures is part of the scenario.

## Dependencies
- no explicit external crate dependency; it primarily exercises the compiler and standard prelude available to UI tests.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 6 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Generic inference, implied bounds, and normalization behavior are solver-sensitive; changes can turn one diagnostic into a different obligation failure.

## Test/build signals
- inline expectations define 6 diagnostic marker(s), including `ERROR generic parameters cannot use `Self` in their defaults [E0735]`; `ERROR generic parameters cannot use `Self` in their defaults [E0735]`; `ERROR generic parameters cannot use `Self` in their defaults [E0735]`; `ERROR generic parameters cannot use `Self` in their defaults [E0735]`; `ERROR generic parameters cannot use `Self` in their defaults [E0735]`; `ERROR generic parameters cannot use `Self` in their defaults [E0735]`.
- crate attributes observed: `crate_type="lib"`.
