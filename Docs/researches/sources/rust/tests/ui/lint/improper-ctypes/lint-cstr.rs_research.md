# Research: sources/rust/tests/ui/lint/improper-ctypes/lint-cstr.rs

## Purpose
Exercises FFI type-layout validation lints for extern declarations or exported ABI surfaces using the concrete types declared in this file. This source is a FFI safety lint UI test and should be read as part of the Rust UI test suite rather than as reusable library code.

## Important APIs/Data Structures
- Crate-level attributes: #![crate_type = "lib"], #![deny(improper_ctypes, improper_ctypes_definitions)]
- Lint knobs referenced: lint improper_ctypes, lint improper_ctypes_definitions
- Linkage/FFI attributes and extern surfaces: extern ABI C, extern ABI C, extern ABI C, extern ABI C, extern ABI C
- Declared Rust items include struct fn, const std, const std, const std, const std, const std, const std, fn take_cstr, fn take_cstr_ref, fn take_cstring.

## Control Flow
- Compiletest first applies directives such as expected diagnostic: ^ ERROR `extern` block uses type `CStr`, which is not FFI-safe, expected diagnostic: | HELP consider passing a `*const std::ffi::c_char` instead, and use `CStr::as_ptr()`, expected diagnostic: ^ ERROR `extern` block uses type `CStr`, which is not FFI-safe, expected diagnostic: | HELP consider passing a `*const std::ffi::c_char` instead, and use `CStr::as_ptr()`, expected diagnostic: ^ ERROR `extern` block uses type `CString`, which is not FFI-safe, expected diagnostic: | HELP consider passing a `*const std::ffi::c_char` instead, and use `CStr::as_ptr()`, expected diagnostic: ^ ERROR `extern` block uses type `CString`, which is not FFI-safe, expected diagnostic: | HELP consider passing a `*const std::ffi::c_char` instead, and use `CStr::as_ptr()`.
- The crate is library-like or auxiliary; compiletest consumes its declarations from another test or checks diagnostics during compilation.
- Inline `//~` annotations bind expected diagnostics to the exact declarations or expressions that should trigger them.

## Dependencies
- use std::ffi::{CStr, CString}
- Depends on rustc lint passes and compiletest expected-output comparison.
- Uses standard library APIs or marker/types visible in the source.

## Integration Points
- Integrates with rustc lint registration, lint-level resolution, macro expansion spans, HIR/type checking, and compiletest stderr normalization.

## Risks
- Diagnostic wording, span placement, or suggestion applicability changes require synchronized `.stderr` updates even if compiler behavior is correct.
- Lint tests are sensitive to lint level precedence, macro hygiene, type-inference timing, and future changes in default lint groups.
- Unsafe/FFI constructs are present only to exercise compiler validation and should not be treated as production-safe examples.

## Test/Build Signals
- Expected diagnostics include expected ^ ERROR `extern` block uses type `CStr`, which is not FFI-safe, expected | HELP consider passing a `*const std::ffi::c_char` instead, and use `CStr::as_ptr()`, expected ^ ERROR `extern` block uses type `CStr`, which is not FFI-safe, expected | HELP consider passing a `*const std::ffi::c_char` instead, and use `CStr::as_ptr()`, expected ^ ERROR `extern` block uses type `CString`, which is not FFI-safe, expected | HELP consider passing a `*const std::ffi::c_char` instead, and use `CStr::as_ptr()`, expected ^ ERROR `extern` block uses type `CString`, which is not FFI-safe, expected | HELP consider passing a `*const std::ffi::c_char` instead, and use `CStr::as_ptr()`.
- Failure signal is intentional and must match the annotated diagnostic or runtime/link failure pattern.
