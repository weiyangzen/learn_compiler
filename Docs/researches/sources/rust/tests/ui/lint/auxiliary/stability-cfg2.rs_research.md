# Research: sources/rust/tests/ui/lint/auxiliary/stability-cfg2.rs

## Purpose
Exercises rustc lint behavior for `stability_cfg2` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![cfg_attr(foo, unstable(feature = "unstable_test_feature", issue = "none"))], #![cfg_attr(not(foo), stable(feature = "test_feature", since = "1.0.0"))], #![feature(staged_api)]

## Control Flow
- Compiletest first applies directives such as compile-flags:--cfg foo.
- The crate is library-like or auxiliary; compiletest consumes its declarations from another test or checks diagnostics during compilation.

## Dependencies
- compile-flags --cfg foo
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Serves as an auxiliary crate; its public items/macros/exports are compiled for another UI test rather than as the primary assertion file.
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.

## Test/Build Signals
- Compiletest directives: compile-flags:--cfg foo.
