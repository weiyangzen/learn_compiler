# Research: sources/rust/tests/ui/lint/issue-103435-extra-parentheses.rs

## Purpose
Exercises rustc lint behavior for `issue_103435_extra_parentheses` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![deny(unused_parens)]
- Declared Rust items include fn main.

## Control Flow
- Compiletest first applies directives such as run-rustfix, expected diagnostic: ^ ERROR unnecessary parentheses around pattern, expected diagnostic: ^ ERROR unnecessary parentheses around pattern, expected diagnostic: ^ ERROR unnecessary parentheses around `if` condition, expected diagnostic: ^ ERROR unexpected parentheses surrounding.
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
- Expected diagnostics include expected ^ ERROR unnecessary parentheses around pattern, expected ^ ERROR unnecessary parentheses around pattern, expected ^ ERROR unnecessary parentheses around `if` condition, expected ^ ERROR unexpected parentheses surrounding.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
