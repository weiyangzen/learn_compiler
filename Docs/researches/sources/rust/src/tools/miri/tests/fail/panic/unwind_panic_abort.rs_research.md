# Research: sources/rust/src/tools/miri/tests/fail/panic/unwind_panic_abort.rs

## Purpose
This failing test exercises Miri panic and unwind handling, including abort mode, bad unwind paths, double panic, thread-local drops, and no_std panic entry points. Source comments describe: Unwinding despite `-C panic=abort` is an error.. The expected diagnostic centers on unwinding past a stack frame that does not allow unwinding. Key exercised mechanisms include unsafe, extern, panic, abort, unwind, and miri_start.

## Important APIs/data structures
Declared items: `fn miri_start_unwind(payload: *mut u8) -> !`, `fn main()`, and `extern fn miri_start_unwind(payload: *mut u8) -> !`. Important exercised APIs/constructs: `unsafe`, `extern`, `panic`, `abort`, `unwind`, and `miri_start`.

## Control flow
Execution enters `main`, and `miri_start` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `miri_start_unwind`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Semantic dependencies include `unsafe`, `extern`, `panic`, `abort`, `unwind`, and `miri_start`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and rustc/Miri ABI and foreign-item resolution.

## Risks
Panic tests depend on panic strategy, unwind support, and drop order, so harness flags and target defaults are part of the behavior being validated. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: unwinding past a stack frame that does not allow unwinding`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
