# Research: sources/rust/src/tools/miri/tests/fail/rc_as_ptr.rs

## Purpose
This failing test exercises a focused Miri regression case. Source comments describe: This should fail even without validation; / Taken from the `Weak::as_ptr` doctest.. The expected diagnostic centers on has been freed. Key exercised mechanisms include unsafe, ptr, Box, and Rc.

## Important APIs/data structures
Declared items: `fn main()`. Important exercised APIs/constructs: `unsafe`, `ptr`, `Box`, and `Rc`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `Rc::new`, `Box::new`, `Rc::downgrade`, `assert`, `ptr::eq`, `Weak::as_ptr`, `assert_eq`, and `drop`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::ptr`, and `use std::rc::{Rc, Weak}`. Semantic dependencies include `unsafe`, `ptr`, `Box`, and `Rc`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, and inline `//~ ERROR` annotations that bind source locations to diagnostics.

## Risks
The fixture is a narrow regression test, so its value depends on preserving the exact harness expectation. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: has been freed`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
