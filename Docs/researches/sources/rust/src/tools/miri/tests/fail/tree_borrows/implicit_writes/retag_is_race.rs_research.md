# Research: sources/rust/src/tools/miri/tests/fail/tree_borrows/implicit_writes/retag_is_race.rs

## Purpose
This failing test exercises Tree Borrows diagnostics for protected accesses, wildcard/exposed pointer behavior, frozen and conflicted states, and implicit write handling. Source comments describe: This is mostly the same test as `tests/pass/tree_borrows/retag_no_race.rs`, but it now fails under implicit writes, meaning that there is now Undefined Behaviour. It has been changed slightly have the same interleaving on all targets.; This test relies on a specific interleaving that cannot be enforced with just barriers. We must remove preemption so that the execution and the error messages are deterministic.. The expected diagnostic centers on /Undefined Behavior: Data race detected between .* non-atomic read on thread .* and .* retag write of type .* on thread .* at .*/. Key exercised mechanisms include unsafe, thread, ptr, read, and write.

## Important APIs/data structures
Declared items: `fn thread_1(x: SendPtr, barrier: Arc<Barrier>)`, `fn thread_2(y: SendPtr, barrier: Arc<Barrier>)`, `fn write(y: &mut u8, v: u8, barrier: &Arc<Barrier>)`, `fn main()`, and `type SendPtr`. Important exercised APIs/constructs: `unsafe`, `thread`, `ptr`, `read`, and `write`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `derive`, `thread_1`, `wait`, `thread_2`, `thread::yield_now`, `write`, `addr_of_mut`, and `Arc::new`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::ptr::addr_of_mut`, `use std::sync::{Arc, Barrier}`, and `use std::thread`. Crate/item attributes include `derive(Copy, Clone)`. Semantic dependencies include `unsafe`, `thread`, `ptr`, `read`, and `write`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
Tree Borrows is model-specific and stateful; small retag, exposure, or protector changes can change which access is reported first. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: /Undefined Behavior: Data race detected between .* non-atomic read on thread .* and .* retag write of type .* on thread .* at .*/`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
