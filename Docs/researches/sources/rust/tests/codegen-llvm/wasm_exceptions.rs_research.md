# Research: sources/rust/tests/codegen-llvm/wasm_exceptions.rs

## Purpose
- LLVM codegen regression test that compiles a small crate and checks emitted LLVM IR for target-specific lowering.
- The scenario is wasm-sensitive, so target feature flags and backend intrinsics are central to the expected result.
- Source has 96 lines and lives in `sources/rust/tests/codegen-llvm`.
- Detected 3 compiletest directive lines.
- Extracted 9 named declarations or implementation blocks for review.

## Important APIs/Data Structures
- `may_panic`: function declared as `fn may_panic()`.
- `log_number`: function declared as `fn log_number(number: usize)`.
- `drop`: function declared as `fn drop(&mut self)`.
- `test_cleanup`: public function declared as `pub fn test_cleanup()`.
- `test_rtry`: public function declared as `pub fn test_rtry()`.
- `test_intrinsic`: public function declared as `pub fn test_intrinsic()`.
- `wasm_throw`: function declared as `fn wasm_throw(tag: i32, ptr: *mut u8) -> !`.
- `LogOnDrop`: data type declared as `struct LogOnDrop`.
- Implementation block `impl Drop for LogOnDrop` supplies methods, trait behavior, or monomorphization roots.

## Control Flow
- The file is primarily a compile/codegen fixture; individual exported or private functions are compiled so test annotations can match their generated artifacts.
- Looping constructs create repeated control-flow regions or test iterator/desugaring behavior.
- Unsafe operations are intentionally present and make backend lowering or validity assumptions part of the test surface.

## Dependencies
- `//@ only-wasm32`
- `//@ [WASMEXN] compile-flags: -C panic=unwind -Z emscripten-wasm-eh`

## Integration Points
- Compiletest consumes the leading `//@` directives for revisions, flags, target filters, auxiliary builds, and expected failure modes.
- Auxiliary crates, imports, or compile flags connect this file to the test harness without requiring broader project context.

## Risks
- Unsafe code or inline assembly can depend on target-specific validity and backend details.
- LLVM IR checks may require updates when LLVM intrinsic names, instruction selection, or target features change without semantic regressions.

## Test/Build Signals
- Directives: //@ only-wasm32; //@ revisions: WASM WASMEXN; //@ [WASMEXN] compile-flags: -C panic=unwind -Z emscripten-wasm-eh.
- Unstable feature gates are present, so the fixture expects a nightly/internal compiler test environment.

## Local Notes
- Representative directives: //@ only-wasm32; //@ revisions: WASM WASMEXN; //@ [WASMEXN] compile-flags: -C panic=unwind -Z emscripten-wasm-eh.
