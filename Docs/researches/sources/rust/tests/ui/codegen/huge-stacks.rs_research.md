# Research: sources/rust/tests/ui/codegen/huge-stacks.rs

## Purpose
This source is a focused Rust UI regression for rustc code generation and backend regression behavior. It targets huge stacks, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `func`, `main`. Constants/statics: `CAP`. Compiler-facing constructs include `LLVM option, intrinsic, or miscompile coverage`, `stack size/coloring behavior`.

## Control Flow
The test enters through `main`; then drives rustc far enough to monomorphize and/or lower the crate to backend codegen artifacts; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for rustc code generation and backend regression behavior. Compiletest directives steer the harness with `revisions: unoptimized optimized`, `[optimized]compile-flags: -O`, `run-pass`, `only-64bit`. Backend integration includes monomorphization, layout/ABI selection, LLVM lowering, and target-option validation where requested by directives.

## Risks
Codegen tests can be target-, optimization-, and LLVM-version-sensitive, especially when checking miscompiles, ABI layout, or backend flags.

## Test/Build Signals
The strongest signal is `run-pass`: the program must compile and execute successfully under compiletest. Compile flags from directives are `[optimized]compile-flags: -O`.
