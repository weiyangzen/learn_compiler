# Research: sources/rust/src/tools/miri/tests/fail/tls_static_leak.rs

## Purpose
This failing test exercises a focused Miri regression case. Source comments describe: / Ensure that leaks through `thread_local` statics *not in the main thread*; / are detected.. The expected diagnostic centers on memory leaked. Key exercised mechanisms include thread, read, Box, and Cell.

## Important APIs/data structures
Declared items: `fn main()`, and `static/const TLS`. Important exercised APIs/constructs: `thread`, `read`, `Box`, and `Cell`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `Cell::new`, `std::thread::spawn`, `set`, `Box::leak`, `Box::new`, `join`, and `unwrap`. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::cell::Cell`. Crate/item attributes include `feature(thread_local)`, and `thread_local`. Semantic dependencies include `thread`, `read`, `Box`, and `Cell`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
The fixture is a narrow regression test, so its value depends on preserving the exact harness expectation. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: memory leaked`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
