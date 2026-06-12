# Research: sources/rust/src/tools/miri/tests/fail/panic/bad_unwind.rs

## Purpose
This failing test exercises Miri panic and unwind handling, including abort mode, bad unwind paths, double panic, thread-local drops, and no_std panic entry points. Source comments describe: Unwinding when the caller ABI is "C" (without "-unwind") is UB.; The opposite version (callee does not allow unwinding) is impossible to. The expected diagnostic centers on unwinding past a stack frame that does not allow unwinding. Key exercised mechanisms include unsafe, extern, panic, unwind, transmute, and write.

## Important APIs/data structures
Declared items: `fn unwind()`, and `fn main()`. Important exercised APIs/constructs: `unsafe`, `extern`, `panic`, `unwind`, `transmute`, and `write`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `version`, `unwind`, `panic`, `std::mem::transmute`, `std::panic::catch_unwind`, and `unwrap_err`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Semantic dependencies include `unsafe`, `extern`, `panic`, `unwind`, `transmute`, and `write`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and rustc/Miri ABI and foreign-item resolution.

## Risks
Panic tests depend on panic strategy, unwind support, and drop order, so harness flags and target defaults are part of the behavior being validated. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: unwinding past a stack frame that does not allow unwinding`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
