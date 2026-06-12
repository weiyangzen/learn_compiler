# Research: sources/rust/tests/ui/for-loop-while/break-outside-loop.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for loop, `for`, `while`, `break`, `continue`, and loop-value semantics.
- The filename `break-outside-loop.rs` narrows the scenario to `break-outside-loop`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `cond`, `foo`, `main`.
- structs: `Foo`.

## Control flow
- The observable control/data-flow emphasis is `while` conditions, `loop` expressions, `break` exits, `continue` edges, closure calls, generic arguments, `where` clauses.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- no explicit external crate dependency; it primarily exercises the compiler and standard prelude available to UI tests.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 9 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.

## Test/build signals
- inline expectations define 9 diagnostic marker(s), including `ERROR: `break` outside of a loop`; `ERROR: `continue` outside of a loop`; `ERROR: `break` inside of a closure`; `ERROR: `continue` inside of a closure`; `ERROR: `break` outside of a loop`; `ERROR use of unreachable label `'lab``.
