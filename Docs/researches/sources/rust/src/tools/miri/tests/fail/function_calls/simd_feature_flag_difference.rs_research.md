# Research: sources/rust/src/tools/miri/tests/fail/function_calls/simd_feature_flag_difference.rs

## Purpose
This failing test exercises Miri validation around direct calls, extern calls, ABI compatibility, exported symbols, return-place aliasing, unwinding, and target-feature gates. Source comments describe: The first and second argument get mixed up here since caller; and callee do not have the same feature flags.. The expected diagnostic centers on unavailable target features. Key exercised mechanisms include unsafe, extern, no_mangle, target_feature, transmute, and copy.

## Important APIs/data structures
Declared items: `fn foo(_y: f32, x: __m256) -> __m256`, `fn bar(x: __m256) -> __m256`, `fn assert_eq_m256(a: __m256, b: __m256)`, and `fn main()`. Important exercised APIs/constructs: `unsafe`, `extern`, `no_mangle`, `target_feature`, `transmute`, and `copy`.

## Control flow
Execution enters `main` and drives the smallest sequence needed to reach the annotated behavior. Notable calls/macros in that path include `target_feature`, `foo`, `bar`, `assert_eq_m256`, and `assert_eq`. Unsafe blocks or declarations are part of the control path, which is expected for a Miri UB/regression fixture. The `//~ ERROR` annotation marks the operation where the harness expects interpretation to stop.

## Dependencies
Imports/modules: `use std::arch::x86_64::*`, and `use std::mem::transmute`. Crate/item attributes include `allow(improper_ctypes_definitions)`, `no_mangle`, and `target_feature(enable = "avx")`. Semantic dependencies include `unsafe`, `extern`, `no_mangle`, `target_feature`, `transmute`, and `copy`.

## Integration points
Miri compiletest fail harness and stderr pattern matching, inline `//~ ERROR` annotations that bind source locations to diagnostics, rustc/Miri ABI and foreign-item resolution, and target-feature validation in rustc and Miri.

## Risks
Call ABI and exported-symbol behavior is platform-sensitive; expected diagnostics can shift when rustc changes call ABI descriptions, symbol lookup, or unwinding enforcement. The reportable failure is tied to the annotated diagnostic text; wording churn can require blessed-output updates even when behavior remains correct. Because the test intentionally uses low-level operations, simplification by the compiler or library changes can hide the intended invalid access.

## Test/build signals
Expected signal: Miri should reject this test and match the inline diagnostic annotations. Annotated failures include `ERROR: unavailable target features`. No extra compiletest directives are present, so default Miri test configuration is the main build signal.
