# Research: sources/rust/src/tools/miri/tests/fail/shims/non_vararg_signature_mismatch.rs

## Purpose
This failing test exercises Miri shim signature and argument validation for foreign functions, filesystem isolation, backtrace APIs, constructors, varargs, and platform-specific hooks. Source comments describe: Declare a variadic function as non-variadic.. The expected diagnostic centers on calling a variadic function with a non-variadic caller-side signature. Key exercised mechanisms include unsafe, extern, and ptr.

## Important APIs/data structures
Declared items: `fn open(path: *const c_char, oflag: c_int) -> c_int`, `fn main()`, and `extern fn open(path: *const c_char, oflag: c_int) -> c_int`. Important exercised APIs/constructs: `unsafe`, `extern`, and `ptr`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `open`, `CString::new`, `OsStr::new`, `as_bytes`, and `as_ptr`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::ffi::{CString, OsStr, c_char, c_int}`, and `use std::os::unix::ffi::OsStrExt`. Semantic dependencies include `unsafe`, `extern`, and `ptr`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and rustc/Miri ABI and foreign-item resolution.

## Risks
Shim tests depend on host/target platform shims and exact foreign signature declarations; platform gating must remain aligned with the harness. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: calling a variadic function with a non-variadic caller-side signature`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
