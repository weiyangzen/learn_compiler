# Research: sources/rust/src/tools/miri/tests/fail/shims/vararg_caller_signature_mismatch.rs

## Purpose
This failing test exercises Miri shim signature and argument validation for foreign functions, filesystem isolation, backtrace APIs, constructors, varargs, and platform-specific hooks. Source comments describe: Declare a non-variadic function as variadic.; Test the error caused by invoking non-vararg shim with a vararg import.. The expected diagnostic centers on ABI mismatch: calling a non-variadic function with a variadic caller-side signature. Key exercised mechanisms include unsafe, extern, and ptr.

## Important APIs/data structures
Declared items: `fn pipe(fds: *mut std::ffi::c_int, ...) -> std::ffi::c_int`, `fn main()`, and `extern fn pipe(fds: *mut std::ffi::c_int, ...) -> std::ffi::c_int`. Important exercised APIs/constructs: `unsafe`, `extern`, and `ptr`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `pipe`, `as_mut_ptr`, and `assert_eq`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Semantic dependencies include `unsafe`, `extern`, and `ptr`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and rustc/Miri ABI and foreign-item resolution.

## Risks
Shim tests depend on host/target platform shims and exact foreign signature declarations; platform gating must remain aligned with the harness. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: ABI mismatch: calling a non-variadic function with a variadic caller-side signature`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
