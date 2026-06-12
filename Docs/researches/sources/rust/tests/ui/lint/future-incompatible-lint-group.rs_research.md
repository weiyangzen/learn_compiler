# Research: sources/rust/tests/ui/lint/future-incompatible-lint-group.rs

## Purpose
Exercises rustc lint behavior for `future_incompatible_lint_group` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![deny(future_incompatible)]
- Lint knobs referenced: lint future_incompatible
- Declared Rust items include enum E, trait Tr1, trait Tr2, impl Tr1 for E, type V, type V, fn foo, fn foo, fn f, fn main.

## Control Flow
- Compiletest first applies directives such as edition:2015, expected diagnostic: ^ ERROR ambiguous associated item, expected diagnostic: | WARN this was previously accepted, expected diagnostic: ^ WARN anonymous parameters are deprecated, expected diagnostic: | WARN this is accepted in the current edition.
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
- Expected diagnostics include expected ^ ERROR ambiguous associated item, expected | WARN this was previously accepted, expected ^ WARN anonymous parameters are deprecated, expected | WARN this is accepted in the current edition.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
