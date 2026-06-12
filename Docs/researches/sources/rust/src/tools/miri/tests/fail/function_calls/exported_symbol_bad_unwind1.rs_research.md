# Research: sources/rust/src/tools/miri/tests/fail/function_calls/exported_symbol_bad_unwind1.rs

## Purpose
This failing test exercises Miri validation around direct calls, extern calls, ABI compatibility, exported symbols, return-place aliasing, unwinding, and target-feature gates. The expected diagnostic centers on unwinding past a stack frame that does not allow unwinding. Key exercised mechanisms include unsafe, extern, no_mangle, panic, and unwind.

## Important APIs/data structures
Declared items: `fn unwind()`, `fn main()`, and `extern fn unwind()`. Important exercised APIs/constructs: `unsafe`, `extern`, `no_mangle`, `panic`, and `unwind`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `unwind`, and `panic`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Crate/item attributes include `no_mangle`. Semantic dependencies include `unsafe`, `extern`, `no_mangle`, `panic`, and `unwind`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and rustc/Miri ABI and foreign-item resolution.

## Risks
Call ABI and exported-symbol behavior is platform-sensitive; expected diagnostics can shift when rustc changes call ABI descriptions, symbol lookup, or unwinding enforcement. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: unwinding past a stack frame that does not allow unwinding`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
