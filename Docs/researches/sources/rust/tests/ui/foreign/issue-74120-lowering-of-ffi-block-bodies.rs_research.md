# Research: sources/rust/tests/ui/foreign/issue-74120-lowering-of-ffi-block-bodies.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for foreign item and FFI declaration checking.
- The filename `issue-74120-lowering-of-ffi-block-bodies.rs` narrows the scenario to `issue-74120-lowering-of-ffi-block-bodies`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `f`, `g`.

## Control flow
- The observable control/data-flow emphasis is `extern` blocks.
- The named functions form the callable surface used by the compiler test; type checking and lowering of their signatures is part of the scenario.

## Dependencies
- compile flags: `compile-flags: --crate-type=lib`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 1 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Target ABI, symbol, or codegen assumptions may vary across platforms, so compile flags and ignore directives should be preserved carefully.

## Test/build signals
- harness directives include `compile-flags: --crate-type=lib`.
- inline expectations define 1 diagnostic marker(s), including `ERROR incorrect function inside `extern` block`.
