# Research: sources/rust/tests/ui/lint/dead-code/allow-or-expect-dead_code-114557.rs

## Purpose
Exercises the `dead_code` lint for a narrow item reachability pattern, ensuring rustc warns or stays silent for the constructs in this file. This source is a dead_code lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![warn(dead_code)]
- Lint knobs referenced: lint dead_code
- Declared Rust items include fn f, fn g, fn main.

## Control Flow
- Compiletest first applies directives such as check-pass, revisions: allow expect.
- The same source is compiled under multiple revisions, so `cfg`/`cfg_attr` branches select different attributes or command-line expectations.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.

## Dependencies
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.
- Revision names are public integration points because they drive `cfg` values and expected stderr/run outcomes.

## Risks
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.

## Test/Build Signals
- Compiletest directives: check-pass, revisions: allow expect.
- Passing signal is successful compiletest execution under the selected mode and target filters.
