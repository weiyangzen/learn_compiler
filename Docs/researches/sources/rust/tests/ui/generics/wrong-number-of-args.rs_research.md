# Research: sources/rust/tests/ui/generics/wrong-number-of-args.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for generic parameter parsing, defaults, inference, name resolution, and diagnostics.
- The filename `wrong-number-of-args.rs` narrows the scenario to `wrong-number-of-args`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `main`.
- traits: `NonGeneric`, `GenericLifetime`, `GenericType`, `NonGenericAT`, `GenericLifetimeAT`, `GenericTypeAT`, `GenericLifetimeTypeAT`, `GenericTypeTypeAT`, `GenericLifetimeLifetimeAT`, `GenericLifetimeLifetimeTypeAT`.
- structs: `Ty`.
- type aliases: `A`, `B`, `C`, `D`, `E`, `F`, `G`, `AssocTy`, `H`.

## Control flow
- The observable control/data-flow emphasis is `for` iteration, generic arguments.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- imports: `std::collections::HashMap`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 149 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Generic inference, implied bounds, and normalization behavior are solver-sensitive; changes can turn one diagnostic into a different obligation failure.

## Test/build signals
- inline expectations define 149 diagnostic marker(s), including `ERROR struct takes 0 lifetime arguments but 1 lifetime argument`; `HELP remove the unnecessary generics`; `ERROR struct takes 0 lifetime arguments but 1 lifetime argument`; `ERROR struct takes 0 generic arguments but 1 generic argument`; `HELP remove the lifetime argument`; `HELP remove the unnecessary generic argument`.
