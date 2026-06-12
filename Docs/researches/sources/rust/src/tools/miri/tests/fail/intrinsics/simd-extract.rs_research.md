# Research: sources/rust/src/tools/miri/tests/fail/intrinsics/simd-extract.rs

## Purpose
This failing test exercises Miri implementations of Rust intrinsics, including arithmetic preconditions, pointer arithmetic, SIMD operations, validity checks, and intrinsic fallback behavior. The expected diagnostic centers on index 4 is out-of-bounds. Key exercised mechanisms include unsafe, simd, intrinsics, and simd_extract.

## Important APIs/data structures
Declared items: `fn main()`. Important exercised APIs/constructs: `unsafe`, `simd`, `intrinsics`, and `simd_extract`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `i32x4::splat`, and `std::intrinsics::simd::simd_extract`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::simd::*`. Crate/item attributes include `feature(portable_simd, core_intrinsics)`. Semantic dependencies include `unsafe`, `simd`, `intrinsics`, and `simd_extract`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and Rust intrinsic lowering as interpreted by Miri.

## Risks
Intrinsic semantics are tightly coupled to rustc and LLVM contracts; diagnostic wording and edge-case preconditions can drift as intrinsics are stabilized or reimplemented. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: index 4 is out-of-bounds`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
