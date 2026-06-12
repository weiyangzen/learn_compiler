# Research: sources/rust/src/tools/miri/tests/fail/shims/backtrace/bad-backtrace-resolve-flags.rs

## Purpose
This failing test exercises Miri shim signature and argument validation for foreign functions, filesystem isolation, backtrace APIs, constructors, varargs, and platform-specific hooks. Source comments describe: miri_resolve_frame will error from an invalid backtrace before it will from invalid flags. The expected diagnostic centers on unsupported operation: unknown `miri_resolve_frame` flags 2. Key exercised mechanisms include unsafe, extern, ptr, and repr.

## Important APIs/data structures
Declared items: `fn miri_backtrace_size(flags: u64) -> usize`, `fn miri_get_backtrace(flags: u64, buf: *mut *mut ()`, `fn miri_resolve_frame(ptr: *mut ()`, `fn main()`, `type MiriFrame`, and `extern fn miri_backtrace_size(flags: u64) -> usize`. Important exercised APIs/constructs: `unsafe`, `extern`, `ptr`, and `repr`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `repr`, `mut`, `miri_backtrace_size`, `miri_get_backtrace`, `miri_resolve_frame`, `std::ptr::null_mut`, and `as_mut_ptr`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Crate/item attributes include `repr(C)`. Semantic dependencies include `unsafe`, `extern`, `ptr`, and `repr`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and rustc/Miri ABI and foreign-item resolution.

## Risks
Shim tests depend on host/target platform shims and exact foreign signature declarations; platform gating must remain aligned with the harness. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR:  unsupported operation: unknown `miri_resolve_frame` flags 2`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
