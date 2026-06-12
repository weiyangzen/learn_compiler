# Research: sources/rust/src/tools/miri/tests/fail/intrinsics/copy_unaligned.rs

## Purpose
This failing test exercises Miri implementations of Rust intrinsics, including arithmetic preconditions, pointer arithmetic, SIMD operations, validity checks, and intrinsic fallback behavior. Source comments describe: Even copying 0 elements to something unaligned should error; Directly call intrinsic to avoid debug assertions in the `std::ptr` version.. The expected diagnostic centers on accessing memory with alignment 1, but alignment 2 is required. Key exercised mechanisms include unsafe, intrinsics, ptr, copy, align, and copy_nonoverlapping.

## Important APIs/data structures
Declared items: `fn main()`. Important exercised APIs/constructs: `unsafe`, `intrinsics`, `ptr`, `copy`, `align`, and `copy_nonoverlapping`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `wrapping_add`, and `std::intrinsics::copy_nonoverlapping`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: none beyond the Rust prelude and items declared in the file. Crate/item attributes include `feature(core_intrinsics)`. Semantic dependencies include `unsafe`, `intrinsics`, `ptr`, `copy`, `align`, and `copy_nonoverlapping`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and Rust intrinsic lowering as interpreted by Miri.

## Risks
Intrinsic semantics are tightly coupled to rustc and LLVM contracts; diagnostic wording and edge-case preconditions can drift as intrinsics are stabilized or reimplemented. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: accessing memory with alignment 1, but alignment 2 is required`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
