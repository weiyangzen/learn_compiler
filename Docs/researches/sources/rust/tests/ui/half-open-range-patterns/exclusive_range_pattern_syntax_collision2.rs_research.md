# Research: sources/rust/tests/ui/half-open-range-patterns/exclusive_range_pattern_syntax_collision2.rs

## Purpose
- This Rust UI source is a focused regression/diagnostic test for half-open range pattern syntax, exhaustiveness, type checking, and feature gating.
- The filename `exclusive_range_pattern_syntax_collision2.rs` narrows the scenario to `exclusive_range_pattern_syntax_collision2`, and the body uses the local declarations plus inline expectations to lock compiler behavior.

## Important APIs and data structures
- functions: `main`.
- The test also depends on nightly-only surface area through `half_open_range_patterns_in_slices`.

## Control flow
- The observable control/data-flow emphasis is `match` dispatch, range patterns.
- `main` is the harness entry point and drives the expressions that should either compile, run, or produce the annotated diagnostics.

## Dependencies
- feature gates: `half_open_range_patterns_in_slices`.

## Integration points
- Integrated with Rust compiletest as a `tests/ui` input; diagnostics are validated through inline markers and any adjacent `.stderr`/revision output files.
- It exercises compiler front-end stages such as parsing, HIR lowering, type checking, trait solving, borrow checking, or codegen according to the language feature under test.

## Risks
- Diagnostic text and span assertions are brittle: small parser, trait-solver, or suggestion changes may require synchronized stderr updates.
- The 2 inline diagnostic marker(s) make this test sensitive to error ordering and recovery behavior.

## Test/build signals
- inline expectations define 2 diagnostic marker(s), including `ERROR pattern requires 2 elements but array has 3`; `ERROR mismatched types`.
- crate attributes observed: `feature(half_open_range_patterns_in_slices)`.
