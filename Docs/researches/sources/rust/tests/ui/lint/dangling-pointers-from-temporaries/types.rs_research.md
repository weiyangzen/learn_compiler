# Research: sources/rust/tests/ui/lint/dangling-pointers-from-temporaries/types.rs

## Purpose
Exercises dangling pointer diagnostics for addresses or raw pointers derived from temporaries and local values. This source is a dangling pointer lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![deny(dangling_pointers_from_temporaries)], #![feature(sync_unsafe_cell)]
- Lint knobs referenced: lint dangling_pointers_from_temporaries
- Declared Rust items include struct AsPtrFake, impl AsPtrFake, fn as_ptr, fn declval, fn main.

## Control Flow
- Compiletest first applies directives such as expected diagnostic: ^ ERROR dangling pointer because temporary `CString`, expected diagnostic: ^ ERROR dangling pointer because temporary `String`, expected diagnostic: ^ ERROR dangling pointer because temporary `Vec<u8>`, expected diagnostic: ^ ERROR dangling pointer because temporary `Box<CString>`, expected diagnostic: ^ ERROR dangling pointer because temporary `Box<[u8]>`, expected diagnostic: ^ ERROR dangling pointer because temporary `Box<str>`, expected diagnostic: ^ ERROR dangling pointer because temporary `Box<CStr>`, expected diagnostic: ^ ERROR dangling pointer because temporary `[u8; 10]`.
- The crate entry point is `main`; it either stays empty or performs the minimal calls/comparisons needed to trigger the lint or linker path.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- use std::cell::{Cell, SyncUnsafeCell, UnsafeCell}
- use std::ffi::{CStr, CString}
- use std::mem::MaybeUninit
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
- Expected diagnostics include expected ^ ERROR dangling pointer because temporary `CString`, expected ^ ERROR dangling pointer because temporary `String`, expected ^ ERROR dangling pointer because temporary `Vec<u8>`, expected ^ ERROR dangling pointer because temporary `Box<CString>`, expected ^ ERROR dangling pointer because temporary `Box<[u8]>`, expected ^ ERROR dangling pointer because temporary `Box<str>`, expected ^ ERROR dangling pointer because temporary `Box<CStr>`, expected ^ ERROR dangling pointer because temporary `[u8; 10]`.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
