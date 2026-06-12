# Research: sources/rust/tests/ui/lint/improper-ctypes/lint-fn.rs

## Purpose
Exercises FFI type-layout validation lints for extern declarations or exported ABI surfaces using the concrete types declared in this file. This source is a FFI safety lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![allow(private_interfaces)], #![deny(improper_ctypes_definitions)]
- Lint knobs referenced: lint improper_ctypes, lint improper_ctypes_definitions
- Linkage/FFI attributes and extern surfaces: extern ABI C, extern ABI C, extern ABI C, extern ABI C, extern ABI C, extern ABI C, extern ABI C, extern ABI C
- Declared Rust items include struct StructWithProjection, struct StructWithProjectionAndLifetime, struct ZeroSize, struct Foo, struct TransparentI128, struct TransparentStr, struct TransparentBadFn, struct TransparentInt, struct TransparentRef, struct TransparentLifetime.

## Control Flow
- Compiletest first applies directives such as expected diagnostic: ^ ERROR: uses type `[u32]`, expected diagnostic: ^ ERROR: uses type `str`, expected diagnostic: ^ ERROR: uses type `Box<[u8]>`, expected diagnostic: ^ ERROR: uses type `Box<str>`, expected diagnostic: ^ ERROR: uses type `Box<dyn Trait>`, expected diagnostic: ^ ERROR uses type `char`, expected diagnostic: ^ ERROR uses type `(i32, i32)`, expected diagnostic: ^ ERROR uses type `(i32, i32)`.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- use std::default::Default
- use std::marker::PhantomData
- use std::ffi::{c_int, c_uint}
- Depends on rustc lint passes and compiletest expected-output comparison.
- Uses standard library APIs or marker/types visible in the source.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Expected diagnostics include expected ^ ERROR: uses type `[u32]`, expected ^ ERROR: uses type `str`, expected ^ ERROR: uses type `Box<[u8]>`, expected ^ ERROR: uses type `Box<str>`, expected ^ ERROR: uses type `Box<dyn Trait>`, expected ^ ERROR uses type `char`, expected ^ ERROR uses type `(i32, i32)`, expected ^ ERROR uses type `(i32, i32)`.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
