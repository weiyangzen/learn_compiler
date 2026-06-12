# Research: sources/rust/tests/ui/lint/internal_features.rs

## Purpose
Exercises rustc lint behavior for `internal_features` using a compact UI-test crate with expected warnings or errors embedded in comments. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![forbid(internal_features)], #![feature(intrinsics, panic_internals)]
- Lint knobs referenced: lint internal_features
- Declared Rust items include const T, fn copy_nonoverlapping, fn main.

## Control Flow
- Compiletest first applies directives such as expected diagnostic: ^ ERROR: internal, expected diagnostic: | ERROR: internal.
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
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Expected diagnostics include expected ^ ERROR: internal, expected | ERROR: internal.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
