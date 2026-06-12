# Research: sources/rust/tests/ui/lint/dead-code/lint-dead-code-2.rs

## Purpose
Exercises the `dead_code` lint for a narrow item reachability pattern, ensuring rustc warns or stays silent for the constructs in this file. This source is a dead_code lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![allow(unused_variables)], #![deny(dead_code)], #![feature(rustc_attrs)]
- Lint knobs referenced: lint dead_code
- Declared Rust items include struct Foo, trait Bar, impl Bar for Foo, fn bar1, fn bar2, fn bar1, fn live_fn, fn dead_fn, fn used_fn, fn actual_main.

## Control Flow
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
- Expected diagnostics include expected ERROR: function `dead_fn` is never used, expected ERROR: function `main` is never used.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
