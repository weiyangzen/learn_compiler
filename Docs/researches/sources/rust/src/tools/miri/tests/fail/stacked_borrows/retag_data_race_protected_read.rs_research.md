# Research: sources/rust/src/tools/miri/tests/fail/stacked_borrows/retag_data_race_protected_read.rs

## Purpose
This failing test exercises Stacked Borrows diagnostics for invalidated tags, protector violations, raw/shared/unique borrow interactions, and retagging behavior. Source comments describe: We do a protected mutable retag (but no write!) in this thread.; We do a read in the main thread.. The expected diagnostic centers on Data race detected between (1) non-atomic read on thread `main` and (2) retag write of type `i32` on thread `unnamed-1`. Key exercised mechanisms include unsafe, thread, ptr, read, and write.

## Important APIs/data structures
Declared items: `fn main()`, `fn retag(_x: &mut i32)`, and `type SendPtr`. Important exercised APIs/constructs: `unsafe`, `thread`, `ptr`, `read`, and `write`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `derive`, `thread::spawn`, `retag`, `between`, `and`, `read`, `join`, and `unwrap`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::thread`. Crate/item attributes include `derive(Copy, Clone)`. Semantic dependencies include `unsafe`, `thread`, `ptr`, `read`, and `write`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Stacked Borrows tag-stack behavior is intentionally precise and model-specific; retag timing or protector rule changes can alter exact spans and messages. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: Data race detected between (1) non-atomic read on thread `main` and (2) retag write of type `i32` on thread `unnamed-1``. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
