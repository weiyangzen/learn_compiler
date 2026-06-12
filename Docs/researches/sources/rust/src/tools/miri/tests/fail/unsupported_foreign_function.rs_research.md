# Research: sources/rust/src/tools/miri/tests/fail/unsupported_foreign_function.rs

## Purpose
This failing test exercises a focused Miri regression case. The expected diagnostic centers on unsupported operation: can't call foreign function `foo`. Key exercised mechanisms include unsafe, and extern.

## Important APIs/data structures
Declared items: `fn main()`, `fn foo()`, and `extern fn foo()`. Important exercised APIs/constructs: `unsafe`, and `extern`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `foo`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Semantic dependencies include `unsafe`, and `extern`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and rustc/Miri ABI and foreign-item resolution.

## Risks
The fixture is a narrow regression test, so its value depends on preserving the exact harness expectation. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: unsupported operation: can't call foreign function `foo``. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
