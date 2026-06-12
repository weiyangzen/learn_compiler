# Research: sources/rust/src/tools/miri/tests/fail/tls/tls_static_dealloc.rs

## Purpose
This failing test exercises Miri thread-local storage cleanup and leak/deallocation diagnostics. Source comments describe: Ensure that thread-local statics get deallocated when the thread dies.. The expected diagnostic centers on has been freed. Key exercised mechanisms include unsafe, thread, ptr, and read.

## Important APIs/data structures
Declared items: `fn main()`, `type SendRaw`, and `static/const TLS`. Important exercised APIs/constructs: `unsafe`, `thread`, `ptr`, and `read`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `std::thread::spawn`, `addr_of`, `join`, and `unwrap`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::ptr::addr_of`. Crate/item attributes include `feature(thread_local)`, and `thread_local`. Semantic dependencies include `unsafe`, `thread`, `ptr`, and `read`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
TLS cleanup depends on runtime teardown order and leak reporting configuration. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: has been freed`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
