# Research: sources/rust/tests/ui/frontmatter/fence-unclosed-3.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for Rust frontmatter tokenization, fence placement, and diagnostic recovery.
- The filename `fence-unclosed-3.rs` narrows the scenario to `fence-unclosed-3`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `foo`.
- The test also depends on nightly-only surface area through `frontmatter`.

## Control flow
- The observable control/data-flow emphasis is `for` iteration, `match` dispatch.
- The named functions form the callable surface used by the compiler test; type checking and lowering of their signatures is part of the scenario.

## Dependencies
- compile flags: `compile-flags: --crate-type lib`.
- feature gates: `frontmatter`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 4 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Parser recovery around fences and frontmatter positioning can cascade, so edits should preserve the exact token layout being tested.

## Test/build signals
- harness directives include `compile-flags: --crate-type lib`.
- inline expectations define 4 diagnostic marker(s), including `ERROR: frontmatter close does not match the opening`; `ERROR: invalid preceding whitespace for frontmatter close`; `ERROR: extra characters after frontmatter close are not allowed`; `ERROR: unexpected closing delimiter: `}``.
- crate attributes observed: `feature(frontmatter)`.
