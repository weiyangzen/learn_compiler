# Research: sources/rust/tests/ui/lint/issue-47775-nested-macro-unnecessary-parens-arg.rs

## Purpose
Exercises rustc lint behavior for `issue_47775_nested_macro_unnecessary_parens_arg` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![warn(unused_parens)]
- Lint knobs referenced: lint dead_code
- Declared Rust items include fn the_moth_for_the_star, fn the_night_for_the_morrow, fn main, macro_rules! the_worship_the_heart_lifts_above, macro_rules! and_the_heavens_reject_not.
- Macro expansion is part of the API surface being linted or used by an auxiliary crate.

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
