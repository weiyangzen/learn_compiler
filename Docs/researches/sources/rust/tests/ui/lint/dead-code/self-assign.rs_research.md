# Research: sources/rust/tests/ui/lint/dead-code/self-assign.rs

## Purpose
Exercises the `dead_code` lint for a narrow item reachability pattern, ensuring rustc warns or stays silent for the constructs in this file. This source is a dead_code lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![allow(unused_assignments)], #![warn(dead_code)]
- Lint knobs referenced: lint dead_code, lint warnings
- Declared Rust items include struct S, struct N0, struct N1, struct N2, struct N3, fn main, macro_rules! assign_to_y.
- Macro expansion is part of the API surface being linted or used by an auxiliary crate.

## Control Flow
- Compiletest first applies directives such as check-pass, expected diagnostic: ^ WARNING: useless assignment of variable of type `i32` to itself, expected diagnostic: ^ WARNING: useless assignment of variable of type `i32` to itself, expected diagnostic: ^ WARNING: useless assignment of variable of type `S<'_>` to itself, expected diagnostic: ^ WARNING: useless assignment of field of type `&str` to itself, expected diagnostic: ^ WARNING: useless assignment of field of type `Box<i32>` to itself, expected diagnostic: ^ WARNING: useless assignment of field of type `i32` to itself.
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
- Expected diagnostics include expected ^ WARNING: useless assignment of variable of type `i32` to itself, expected ^ WARNING: useless assignment of variable of type `i32` to itself, expected ^ WARNING: useless assignment of variable of type `S<'_>` to itself, expected ^ WARNING: useless assignment of field of type `&str` to itself, expected ^ WARNING: useless assignment of field of type `Box<i32>` to itself, expected ^ WARNING: useless assignment of field of type `i32` to itself.
- Passing signal is successful compiletest execution under the selected mode and target filters.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
