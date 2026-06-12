# Research: sources/rust/tests/ui/generics/export-name-on-generics.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for generic parameter parsing, defaults, inference, name resolution, and diagnostics.
- The filename `export-name-on-generics.rs` narrows the scenario to `export-name-on-generics`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `foo`, `bar`, `baz`, `qux`, `foo2`, `main`.
- traits: `Trait1`, `Trait2`, `Trait3`, `Trait4`, `Trait5`.
- structs: `Foo`, `Bar`, `Baz`.

## Control flow
- The observable control/data-flow emphasis is `for` iteration, `extern` blocks, generic arguments.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- no explicit external crate dependency; it primarily exercises the compiler and standard prelude available to UI tests.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 17 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Generic inference, implied bounds, and normalization behavior are solver-sensitive; changes can turn one diagnostic into a different obligation failure.

## Test/build signals
- harness directives include `run-rustfix`.
- inline expectations define 17 diagnostic marker(s), including `ERROR functions generic over types or consts must be mangled`; `ERROR functions generic over types or consts must be mangled`; `ERROR functions generic over types or consts must be mangled`; `ERROR functions generic over types or consts must be mangled`; `ERROR functions generic over types or consts must be mangled`; `ERROR functions generic over types or consts must be mangled`.
- crate attributes observed: `allow(dead_code, mismatched_lifetime_syntaxes)`, `deny(no_mangle_generic_items)`.
