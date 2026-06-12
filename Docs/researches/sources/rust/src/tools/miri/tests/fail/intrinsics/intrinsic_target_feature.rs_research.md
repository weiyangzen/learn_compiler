# Research: sources/rust/src/tools/miri/tests/fail/intrinsics/intrinsic_target_feature.rs

## Purpose
This failing test exercises Miri implementations of Rust intrinsics, including arithmetic preconditions, pointer arithmetic, SIMD operations, validity checks, and intrinsic fallback behavior. Source comments describe: Ignore everything except x86 and x86_64; Any new targets that are added to CI should be ignored here.. The expected diagnostic centers on Undefined Behavior: attempted to call intrinsic `llvm.x86.sse41.dpps` that requires missing target feature sse4.1. Key exercised mechanisms include unsafe, extern, link_name, simd, intrinsics, and simd_ffi.

## Important APIs/data structures
Declared items: `fn main()`, `fn minss(a: __m128, b: __m128) -> __m128`, `fn dpps(a: __m128, b: __m128, imm8: u8) -> __m128`, `extern fn minss(a: __m128, b: __m128) -> __m128`, and `extern fn dpps(a: __m128, b: __m128, imm8: u8) -> __m128`. Important exercised APIs/constructs: `unsafe`, `extern`, `link_name`, `simd`, `intrinsics`, and `simd_ffi`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `assert`, `is_x86_feature_detected`, `minss`, and `dpps`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::arch::x86::*`, and `use std::arch::x86_64::*`. Crate/item attributes include `feature(link_llvm_intrinsics, simd_ffi)`, `cfg(target_arch = "x86")`, `cfg(target_arch = "x86_64")`, `allow(improper_ctypes)`, `link_name = "llvm.x86.sse.min.ss"`, and `link_name = "llvm.x86.sse41.dpps"`. Semantic dependencies include `unsafe`, `extern`, `link_name`, `simd`, `intrinsics`, and `simd_ffi`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, and rustc/Miri ABI and foreign-item resolution.

## Risks
Intrinsic semantics are tightly coupled to rustc and LLVM contracts; diagnostic wording and edge-case preconditions can drift as intrinsics are stabilized or reimplemented. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: Undefined Behavior: attempted to call intrinsic `llvm.x86.sse41.dpps` that requires missing target feature sse4.1`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
