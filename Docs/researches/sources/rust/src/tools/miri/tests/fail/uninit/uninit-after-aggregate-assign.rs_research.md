# Research: sources/rust/src/tools/miri/tests/fail/uninit/uninit-after-aggregate-assign.rs

## Purpose
This failing test exercises Miri detection of uninitialized bytes, padding reads, aggregate assignment effects, and diagnostics for allocations with uninitialized state. The expected diagnostic centers on encountered uninitialized memory. Key exercised mechanisms include intrinsics, ptr, and repr.

## Important APIs/data structures
Declared items: `fn main()`, and `type S`. Important exercised APIs/constructs: `intrinsics`, `ptr`, and `repr`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `repr`, `custom_mir`, and `ptr::addr_of_mut`. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::intrinsics::mir::*`, and `use std::ptr`. Crate/item attributes include `feature(core_intrinsics)`, `feature(custom_mir)`, `repr(C)`, and `custom_mir(dialect = "runtime", phase = "optimized")`. Semantic dependencies include `intrinsics`, `ptr`, and `repr`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and Rust intrinsic lowering as interpreted by Miri.

## Risks
Uninitialized-byte diagnostics are sensitive to layout, padding, and scalar validity rules; compiler optimizations can affect where reads become observable. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: encountered uninitialized memory`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
