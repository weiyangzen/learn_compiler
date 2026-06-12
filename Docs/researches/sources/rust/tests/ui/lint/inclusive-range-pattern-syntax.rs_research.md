# Research: sources/rust/tests/ui/lint/inclusive-range-pattern-syntax.rs

## Purpose
Exercises rustc lint behavior for `inclusive_range_pattern_syntax` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![warn(ellipsis_inclusive_range_patterns)]
- Declared Rust items include fn main.

## Control Flow
- Compiletest first applies directives such as edition:2015, check-pass, run-rustfix, expected diagnostic: ^ WARN `...` range patterns are deprecated, expected diagnostic: | WARN this is accepted in the current edition, expected diagnostic: ^ WARN `...` range patterns are deprecated, expected diagnostic: | WARN this is accepted in the current edition.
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

## Test/Build Signals
- Compiletest directives: check-pass.
- Expected diagnostics include expected ^ WARN `...` range patterns are deprecated, expected | WARN this is accepted in the current edition, expected ^ WARN `...` range patterns are deprecated, expected | WARN this is accepted in the current edition.
- Passing signal is successful compiletest execution under the selected mode and target filters.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
