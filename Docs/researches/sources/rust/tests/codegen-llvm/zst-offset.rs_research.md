# Research: sources/rust/tests/codegen-llvm/zst-offset.rs

## Purpose
- LLVM codegen regression test that compiles a small crate and checks emitted LLVM IR for target-specific lowering.
- It includes 7 check/comment expectation lines, so the observable contract is the generated output text rather than normal program output.
- Source has 42 lines and lives in `sources/rust/tests/codegen-llvm`.
- Detected 1 compiletest directive lines.
- Extracted 6 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `helper`: public function declared as `pub fn helper(_: usize)`.
- `scalar_layout`: public function declared as `pub fn scalar_layout(s: &(u64, ()))`.
- `scalarpair_layout`: public function declared as `pub fn scalarpair_layout(s: &(u64, u32, ()))`.
- `vector_layout`: public function declared as `pub fn vector_layout(s: &(U64x4, ()))`.
- `witness`: function declared as `fn witness(_: &impl Sized)`.
- `U64x4`: data type declared as `pub struct U64x4([u64`.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.

## Dependencies
- `//@ compile-flags: -C no-prepopulate-passes -Copt-level=0`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- FileCheck/compiletest output matching consumes `CHECK`-style comments embedded next to the relevant code.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- LLVM IR checks may require updates when LLVM intrinsic names, instruction selection, or target features change without semantic regressions.

## Test/Build Signals
- Directives: //@ compile-flags: -C no-prepopulate-passes -Copt-level=0.
- Output checks: 7 check-like lines constrain emitted IR, debugger output, coverage output, or diagnostics.
- Unstable feature gates are present, so the fixture expects a nightly/internal compiler test environment.

## Local Notes
- Representative directives: //@ compile-flags: -C no-prepopulate-passes -Copt-level=0.
- Representative checks: // CHECK: @helper([[USIZE:i[0-9]+]] %_1); // CHECK-LABEL: @scalar_layout; // CHECK: getelementptr inbounds i8, {{.+}}, [[USIZE]] 8; // CHECK-LABEL: @scalarpair_layout; // CHECK: getelementptr inbounds i8, {{.+}}, [[USIZE]] 12.
