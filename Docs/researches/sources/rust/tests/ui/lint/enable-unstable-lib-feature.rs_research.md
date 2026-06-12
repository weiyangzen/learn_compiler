# Research: sources/rust/tests/ui/lint/enable-unstable-lib-feature.rs

## Purpose
Exercises rustc lint behavior for `enable_unstable_lib_feature` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![feature(unstable_test_feature)], #![deny(non_snake_case)]
- Lint knobs referenced: lint warnings
- Declared Rust items include fn BOGUS, fn main.

## Control Flow
- Compiletest first applies directives such as aux-build:stability-cfg2.rs.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- extern crate stability_cfg2
- aux-build stability-cfg2.rs
- Depends on rustc lint passes and compiletest expected-output comparison.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.
- Uses compiletest auxiliary-build support, so changes to companion crate names or exported symbols can affect this test.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Compiletest directives: aux-build:stability-cfg2.rs.
- Expected diagnostics include expected ERROR.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
