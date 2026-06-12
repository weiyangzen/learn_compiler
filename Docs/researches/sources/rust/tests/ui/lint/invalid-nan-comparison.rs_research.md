# Research: sources/rust/tests/ui/lint/invalid-nan-comparison.rs

## Purpose
Exercises a specific invalid-value or invalid-argument lint path and checks the emitted diagnostic and suggestion behavior. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![feature(f16, f128)]
- Declared Rust items include const TEST, fn main, fn f16, fn f32, fn f64, fn f128, macro_rules! number, macro_rules! number, macro_rules! number, macro_rules! number.
- Macro expansion is part of the API surface being linted or used by an auxiliary crate.

## Control Flow
- Compiletest first applies directives such as check-pass, expected diagnostic: ^ WARN incorrect NaN comparison, expected diagnostic: ^ WARN incorrect NaN comparison, expected diagnostic: ^ WARN incorrect NaN comparison, expected diagnostic: ^ WARN incorrect NaN comparison, expected diagnostic: ^ WARN incorrect NaN comparison, expected diagnostic: ^ WARN incorrect NaN comparison, expected diagnostic: ^ WARN incorrect NaN comparison.
- The test primarily validates successful compilation without relying on runtime behavior.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.

## Test/Build Signals
- Compiletest directives: check-pass.
- Expected diagnostics include expected ^ WARN incorrect NaN comparison, expected ^ WARN incorrect NaN comparison, expected ^ WARN incorrect NaN comparison, expected ^ WARN incorrect NaN comparison, expected ^ WARN incorrect NaN comparison, expected ^ WARN incorrect NaN comparison, expected ^ WARN incorrect NaN comparison, expected ^ WARN incorrect NaN comparison.
- Passing signal is successful compiletest execution under the selected mode and target filters.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
