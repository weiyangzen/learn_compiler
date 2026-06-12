# Research: sources/rust/tests/ui/foreign/issue-91370-foreign-fn-block-impl.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for foreign item and FFI declaration checking.
- The filename `issue-91370-foreign-fn-block-impl.rs` narrows the scenario to `issue-91370-foreign-fn-block-impl`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `f`, `main`.

## Control flow
- The observable control/data-flow emphasis is `for` iteration, `extern` blocks.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- no explicit external crate dependency; it primarily exercises the compiler and standard prelude available to UI tests.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 4 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Target ABI, symbol, or codegen assumptions may vary across platforms, so compile flags and ignore directives should be preserved carefully.

## Test/build signals
- inline expectations define 4 diagnostic marker(s), including `NOTE `extern` blocks define existing foreign functions`; `ERROR incorrect function inside `extern` block`; `NOTE cannot have a body`; `NOTE for more information, visit https://doc.rust-lang.org/std/keyword.extern.html`.
