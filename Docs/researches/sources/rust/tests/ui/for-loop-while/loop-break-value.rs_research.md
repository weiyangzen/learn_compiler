# Research: sources/rust/tests/ui/for-loop-while/loop-break-value.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for loop, `for`, `while`, `break`, `continue`, and loop-value semantics.
- The filename `loop-break-value.rs` narrows the scenario to `loop-break-value`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `never_returns`, `main`.
- The test also depends on nightly-only surface area through `never_type`.

## Control flow
- The observable control/data-flow emphasis is `while` conditions, `loop` expressions, `break` exits, `match` dispatch.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- feature gates: `never_type`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.

## Test/build signals
- harness directives include `run-pass`.
- there are no inline `//~` error markers, so the expected outcome is inferred from pass/build directives or companion stderr files.
- crate attributes observed: `allow(unreachable_code)`, `feature(never_type)`.
