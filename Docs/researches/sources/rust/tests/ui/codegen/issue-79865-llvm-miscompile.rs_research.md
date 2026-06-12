# Research: sources/rust/tests/ui/codegen/issue-79865-llvm-miscompile.rs

## Purpose
This source is a focused Rust UI regression for rustc code generation and backend regression behavior. It targets issue llvm miscompile regression for issue 79865, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`, `first`, `second`, `add_sub`. Compiler-facing constructs include `LLVM option, intrinsic, or miscompile coverage`.

## Control Flow
The test enters through `main`; then drives rustc far enough to monomorphize and/or lower the crate to backend codegen artifacts; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
Imports: `std::arch::x86_64::*`. Unsafe-sensitive code appears 4 time(s).

## Integration Points
This file integrates with Rust compiletest as a UI fixture for rustc code generation and backend regression behavior. Compiletest directives steer the harness with `run-pass`, `only-x86_64`, `compile-flags: -C opt-level=3`. Backend integration includes monomorphization, layout/ABI selection, LLVM lowering, and target-option validation where requested by directives.

## Risks
Codegen tests can be target-, optimization-, and LLVM-version-sensitive, especially when checking miscompiles, ABI layout, or backend flags.

## Test/Build Signals
The strongest signal is `run-pass`: the program must compile and execute successfully under compiletest. Compile flags from directives are `compile-flags: -C opt-level=3`.
