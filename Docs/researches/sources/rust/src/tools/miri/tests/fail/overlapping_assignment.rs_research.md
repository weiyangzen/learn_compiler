# Research: sources/rust/src/tools/miri/tests/fail/overlapping_assignment.rs

## Purpose
This failing test exercises a focused Miri regression case. Source comments describe: It's not that easy to fool the MIR validity check; which wants to prevent overlapping assignments.... The expected diagnostic centers on overlapping ranges. Key exercised mechanisms include intrinsics, ptr, and copy.

## Important APIs/data structures
Declared items: `fn self_copy(ptr1: *mut [i32; 4], ptr2: *mut [i32; 4])`, and `fn main()`. Important exercised APIs/constructs: `intrinsics`, `ptr`, and `copy`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `custom_mir`, `self_copy`, and `std::ptr::addr_of_mut`. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::intrinsics::mir::*`. Crate/item attributes include `feature(core_intrinsics)`, `feature(custom_mir)`, and `custom_mir(dialect = "runtime", phase = "optimized")`. Semantic dependencies include `intrinsics`, `ptr`, and `copy`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and Rust intrinsic lowering as interpreted by Miri.

## Risks
The fixture is a narrow regression test, so its value depends on preserving the exact harness expectation. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: overlapping ranges`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
