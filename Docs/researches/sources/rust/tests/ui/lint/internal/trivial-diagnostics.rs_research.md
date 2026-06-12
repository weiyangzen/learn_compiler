# Research: sources/rust/tests/ui/lint/internal/trivial-diagnostics.rs

## Purpose
Exercises rustc lint behavior for `trivial_diagnostics` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Declared Rust items include fn issue_111280, fn main.

## Control Flow
- Compiletest first applies directives such as compile-flags: -Zunstable-options, expected diagnostic: ^ ERROR cannot find function `struct_span_err`.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- compile-flags -Zunstable-options
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.

## Test/Build Signals
- Compiletest directives: compile-flags: -Zunstable-options.
- Expected diagnostics include expected ERROR cannot find value `msg`, expected ^ ERROR cannot find function `struct_span_err`.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
