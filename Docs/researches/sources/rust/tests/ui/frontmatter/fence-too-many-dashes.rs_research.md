# Research: sources/rust/tests/ui/frontmatter/fence-too-many-dashes.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for Rust frontmatter tokenization, fence placement, and diagnostic recovery.
- The filename `fence-too-many-dashes.rs` narrows the scenario to `fence-too-many-dashes`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `main`.
- The test also depends on nightly-only surface area through `frontmatter`.

## Control flow
- The observable control/data-flow emphasis is straight-line declarations and compile-time checking.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- feature gates: `frontmatter`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 1 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.
- Parser recovery around fences and frontmatter positioning can cascade, so edits should preserve the exact token layout being tested.

## Test/build signals
- inline expectations define 1 diagnostic marker(s), including `? ERROR: too many `-` symbols: frontmatter openings may be delimited by up to 255 `-` symbols`.
- crate attributes observed: `feature(frontmatter)`.
