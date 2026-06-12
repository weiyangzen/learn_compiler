# Research: sources/rust/src/tools/miri/tests/fail/issue-miri-3288-ice-symbolic-alignment-extern-static.rs

## Purpose
This failing test exercises a focused Miri regression case. The expected diagnostic centers on is not supported. Key exercised mechanisms include unsafe, extern, and align.

## Important APIs/data structures
Declared items: `fn main()`, `static/const _dispatch_queue_attr_concurrent`, and `static/const DISPATCH_QUEUE_CONCURRENT`. Important exercised APIs/constructs: `unsafe`, `extern`, and `align`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Semantic dependencies include `unsafe`, `extern`, and `align`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and rustc/Miri ABI and foreign-item resolution.

## Risks
The fixture is a narrow regression test, so its value depends on preserving the exact harness expectation. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: is not supported`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
