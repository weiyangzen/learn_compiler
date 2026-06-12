# Research: sources/rust/src/tools/miri/tests/fail/intrinsics/simd-rem-by-zero.rs

## Purpose
This failing test exercises Miri implementations of Rust intrinsics, including arithmetic preconditions, pointer arithmetic, SIMD operations, validity checks, and intrinsic fallback behavior. The expected diagnostic centers on Undefined Behavior: calculating the remainder with a divisor of zero. Key exercised mechanisms include unsafe, simd, intrinsics, repr, and simd_rem.

## Important APIs/data structures
Declared items: `fn main()`, and `type i32x2`. Important exercised APIs/constructs: `unsafe`, `simd`, `intrinsics`, `repr`, and `simd_rem`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `repr`, `i32x2`, and `simd_rem`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::intrinsics::simd::simd_rem`. Crate/item attributes include `feature(core_intrinsics, repr_simd)`, `repr(simd)`, and `allow(non_camel_case_types)`. Semantic dependencies include `unsafe`, `simd`, `intrinsics`, `repr`, and `simd_rem`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and Rust intrinsic lowering as interpreted by Miri.

## Risks
Intrinsic semantics are tightly coupled to rustc and LLVM contracts; diagnostic wording and edge-case preconditions can drift as intrinsics are stabilized or reimplemented. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: Undefined Behavior: calculating the remainder with a divisor of zero`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
