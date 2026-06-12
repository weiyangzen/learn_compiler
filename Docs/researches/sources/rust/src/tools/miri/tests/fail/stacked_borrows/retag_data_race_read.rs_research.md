# Research: sources/rust/src/tools/miri/tests/fail/stacked_borrows/retag_data_race_read.rs

## Purpose
This failing test exercises Stacked Borrows diagnostics for invalidated tags, protector violations, raw/shared/unique borrow interactions, and retagging behavior. Source comments describe: Make sure that a retag acts like a read for the data race model.. The expected diagnostic centers on Data race detected between (1) retag read on thread `unnamed-1` and (2) non-atomic write on thread `unnamed-2`. Key exercised mechanisms include unsafe, thread, ptr, read, and write.

## Important APIs/data structures
Declared items: `fn thread_1(p: SendPtr)`, `fn thread_2(p: SendPtr)`, `fn main()`, and `type SendPtr`. Important exercised APIs/constructs: `unsafe`, `thread`, `ptr`, `read`, and `write`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `derive`, `thread_1`, `thread_2`, `between`, `and`, `std::ptr::addr_of_mut`, `std::thread::spawn`, and `join`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Crate/item attributes include `derive(Copy, Clone)`. Semantic dependencies include `unsafe`, `thread`, `ptr`, `read`, and `write`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Stacked Borrows tag-stack behavior is intentionally precise and model-specific; retag timing or protector rule changes can alter exact spans and messages. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: Data race detected between (1) retag read on thread `unnamed-1` and (2) non-atomic write on thread `unnamed-2``. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
