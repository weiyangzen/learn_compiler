# Research: sources/rust/tests/ui/lint/improper-ctypes/repr-rust-is-undefined.rs

## Purpose
Exercises FFI type-layout validation lints for extern declarations or exported ABI surfaces using the concrete types declared in this file. This source is a FFI safety lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![deny(improper_ctypes)], #![allow(dead_code)]
- Lint knobs referenced: lint dead_code, lint improper_ctypes
- Linkage/FFI attributes and extern surfaces: extern ABI C
- Declared Rust items include struct A, struct B, struct C, struct D, type A2, type B2, type C2, fn foo, fn bar, fn baz.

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
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Expected diagnostics include expected ERROR type `A`, which is not FFI-safe, expected ERROR type `A`, expected ERROR type `A`, expected ERROR type `A`, expected ERROR type `A`.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
