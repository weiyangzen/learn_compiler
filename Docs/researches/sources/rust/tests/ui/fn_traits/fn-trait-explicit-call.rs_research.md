# Research: sources/rust/tests/ui/fn_traits/fn-trait-explicit-call.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for call trait lowering and explicit `Fn*` invocation behavior.
- The filename `fn-trait-explicit-call.rs` narrows the scenario to `fn-trait-explicit-call`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `say`, `main`.
- The test also depends on nightly-only surface area through `fn_traits`.

## Control flow
- The observable control/data-flow emphasis is `for` iteration, generic arguments.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- feature gates: `fn_traits`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.

## Test/build signals
- harness directives include `run-pass`.
- there are no inline `//~` error markers, so the expected outcome is inferred from pass/build directives or companion stderr files.
- crate attributes observed: `feature(fn_traits)`.
