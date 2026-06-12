# Research: sources/rust/tests/codegen-llvm/wasm_casts_trapping.rs

## Purpose
- LLVM codegen regression test that compiles a small crate and checks emitted LLVM IR for target-specific lowering.
- It includes 64 check/comment expectation lines, so the observable contract is the generated output text rather than normal program output.
- The scenario is wasm-sensitive, so target feature flags and backend intrinsics are central to the expected result.
- Source has 157 lines and lives in `sources/rust/tests/codegen-llvm`.
- Detected 2 compiletest directive lines.
- Extracted 18 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `cast_f64_i64`: public function declared as `pub fn cast_f64_i64(a: f64) -> i64`.
- `cast_f64_i32`: public function declared as `pub fn cast_f64_i32(a: f64) -> i32`.
- `cast_f32_i64`: public function declared as `pub fn cast_f32_i64(a: f32) -> i64`.
- `cast_f32_i32`: public function declared as `pub fn cast_f32_i32(a: f32) -> i32`.
- `cast_f64_u64`: public function declared as `pub fn cast_f64_u64(a: f64) -> u64`.
- `cast_f64_u32`: public function declared as `pub fn cast_f64_u32(a: f64) -> u32`.
- `cast_f32_u64`: public function declared as `pub fn cast_f32_u64(a: f32) -> u64`.
- `cast_f32_u32`: public function declared as `pub fn cast_f32_u32(a: f32) -> u32`.
- `cast_f32_u8`: public function declared as `pub fn cast_f32_u8(a: f32) -> u8`.
- `cast_unchecked_f64_i64`: unsafe function declared as `pub unsafe fn cast_unchecked_f64_i64(a: f64) -> i64`.
- `cast_unchecked_f64_i32`: unsafe function declared as `pub unsafe fn cast_unchecked_f64_i32(a: f64) -> i32`.
- `cast_unchecked_f32_i64`: unsafe function declared as `pub unsafe fn cast_unchecked_f32_i64(a: f32) -> i64`.
- Additional declarations are present; the report samples the first 12 of 18 extracted declarations.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.
- Unsafe operations are intentionally present and make backend lowering or validity assumptions part of the test surface.

## Dependencies
- `//@ only-wasm32`
- `//@ compile-flags: -C target-feature=-nontrapping-fptoint`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- FileCheck/compiletest output matching consumes `CHECK`-style comments embedded next to the relevant code.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- Unsafe code or inline assembly can depend on target-specific validity and backend details.
- LLVM IR checks may require updates when LLVM intrinsic names, instruction selection, or target features change without semantic regressions.

## Test/Build Signals
- Directives: //@ only-wasm32; //@ compile-flags: -C target-feature=-nontrapping-fptoint.
- Output checks: 64 check-like lines constrain emitted IR, debugger output, coverage output, or diagnostics.

## Local Notes
- Representative directives: //@ only-wasm32; //@ compile-flags: -C target-feature=-nontrapping-fptoint.
- Representative checks: // CHECK-LABEL: @cast_f64_i64; // CHECK-NOT: fptosi double {{.*}} to i64; // CHECK-NOT: select i1 {{.*}}, i64 {{.*}}, i64 {{.*}}; // CHECK: {{.*}} call {{.*}} @llvm.fptosi.sat.i64.f64{{.*}}; // CHECK-LABEL: @cast_f64_i32.
