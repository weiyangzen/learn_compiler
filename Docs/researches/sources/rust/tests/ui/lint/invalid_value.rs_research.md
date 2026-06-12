# Research: sources/rust/tests/ui/lint/invalid_value.rs

## Purpose
Exercises a specific invalid-value or invalid-argument lint path and checks the emitted diagnostic and suggestion behavior. This source is a rustc lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![allow(deprecated)], #![deny(invalid_value)], #![feature(never_type, rustc_attrs, pattern_types, pattern_type_macro)]
- Lint knobs referenced: lint invalid_value
- Declared Rust items include struct Ref, struct RefPair, struct Wrap, struct NonBig, struct WrapAroundRange, enum Void, enum WrapEnum, enum Fruit, enum OneFruit, enum OneFruitNonZero.

## Control Flow
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- use std::mem::{self, MaybeUninit}
- use std::ptr::NonNull
- use std::num::NonZero
- use std::pat::pattern_type
- Depends on rustc lint passes and compiletest expected-output comparison.
- Uses standard library APIs or marker/types visible in the source.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Feature gates are intentional; stabilizing, renaming, or removing a feature gate changes the expected behavior.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Expected diagnostics include expected ERROR: does not permit zero-initialization, expected ERROR: does not permit being left uninitialized, expected ERROR: does not permit zero-initialization, expected ERROR: does not permit being left uninitialized, expected ERROR: does not permit zero-initialization, expected ERROR: does not permit being left uninitialized, expected ERROR: does not permit zero-initialization, expected ERROR: does not permit being left uninitialized.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
