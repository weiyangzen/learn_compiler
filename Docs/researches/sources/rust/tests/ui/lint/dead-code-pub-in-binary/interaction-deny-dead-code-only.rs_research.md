# Research: sources/rust/tests/ui/lint/dead-code-pub-in-binary/interaction-deny-dead-code-only.rs

## Purpose
Exercises the `dead_code` and `unused_pub` behavior for public items in binary crates, including allow/deny interactions and exported-item exceptions. This source is a unused-pub/dead-code interaction lint test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![deny(dead_code)]
- Lint knobs referenced: lint dead_code
- Declared Rust items include fn unused_pub_fn, fn main.

## Control Flow
- Compiletest first applies directives such as check-pass.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.

## Dependencies
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.

## Test/Build Signals
- Compiletest directives: check-pass.
- Passing signal is successful compiletest execution under the selected mode and target filters.
