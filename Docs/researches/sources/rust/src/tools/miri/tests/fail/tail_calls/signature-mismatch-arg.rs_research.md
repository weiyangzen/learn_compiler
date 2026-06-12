# Research: sources/rust/src/tools/miri/tests/fail/tail_calls/signature-mismatch-arg.rs

## Purpose
This failing test exercises Miri tail-call validation for calling convention, signature, and return-local lifetime constraints. Source comments describe: but by the time we pass the argument, `f`'s stackframe has already been popped.; error: type i32 passing argument of type u32. The expected diagnostic centers on error: type i32 passing argument of type u32. Key exercised mechanisms include unsafe, transmute, and read.

## Important APIs/data structures
Declared items: `fn main()`, `fn f(x: u32)`, and `fn g(_: i32)`. Important exercised APIs/constructs: `unsafe`, `transmute`, and `read`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `f`, and `g`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Crate/item attributes include `feature(explicit_tail_calls)`, and `allow(incomplete_features)`. Semantic dependencies include `unsafe`, `transmute`, and `read`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Tail-call support is unstable and target-specific; ABI checks and diagnostics may change with rustc tail-call lowering. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `error: type i32 passing argument of type u32`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
