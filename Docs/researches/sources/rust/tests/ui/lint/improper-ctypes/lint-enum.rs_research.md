# Research: sources/rust/tests/ui/lint/improper-ctypes/lint-enum.rs

## Purpose
Exercises FFI type-layout validation lints for extern declarations or exported ABI surfaces using the concrete types declared in this file. This source is a FFI safety lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![allow(dead_code)], #![deny(improper_ctypes)], #![feature(ptr_internals)], #![feature(transparent_unions)]
- Lint knobs referenced: lint dead_code, lint improper_ctypes
- Linkage/FFI attributes and extern surfaces: extern ABI C, extern ABI C, extern ABI C, extern ABI C
- Declared Rust items include struct TransparentStruct, struct Rust, struct NoField, struct Field, enum Z, enum U, enum B, enum T, enum ReprC, enum U8.

## Control Flow
- Compiletest first applies directives such as expected diagnostic: ^ ERROR `extern` block uses type, expected diagnostic: ^ ERROR `extern` block uses type, expected diagnostic: ^ ERROR `extern` block uses type, expected diagnostic: ^ ERROR `extern` block uses type, expected diagnostic: ^ ERROR `extern` block uses type, expected diagnostic: ^ ERROR `extern` block uses type, expected diagnostic: ^ ERROR `extern` block uses type, expected diagnostic: ^ ERROR `extern` block uses type.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- use std::num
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
- Expected diagnostics include expected ERROR `extern` block uses type `U`, expected ERROR `extern` block uses type `B`, expected ERROR `extern` block uses type `T`, expected ^ ERROR `extern` block uses type, expected ERROR `extern` block uses type, expected ERROR `extern` block uses type, expected ^ ERROR `extern` block uses type, expected ^ ERROR `extern` block uses type.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
