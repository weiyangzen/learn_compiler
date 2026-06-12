# Research: sources/rust/tests/ui/codegen/output-slot-init-vs-noninit.rs

## Purpose
This source is a focused Rust UI regression for rustc code generation and backend regression behavior. It targets output slot init vs noninit, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `ret_int_i`, `ret_ext_i`, `ret_int_rec`, `ret_ext_rec`, `ret_ext_mem`, `ret_ext_ext_mem`, `main`. Types/traits: `A`, `Abox`. Compiler-facing constructs include ordinary Rust expressions plus compiletest annotations.

## Control Flow
The test enters through `main`; then drives rustc far enough to monomorphize and/or lower the crate to backend codegen artifacts; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for rustc code generation and backend regression behavior. Compiletest directives steer the harness with `run-pass`. Backend integration includes monomorphization, layout/ABI selection, LLVM lowering, and target-option validation where requested by directives.

## Risks
Codegen tests can be target-, optimization-, and LLVM-version-sensitive, especially when checking miscompiles, ABI layout, or backend flags.

## Test/Build Signals
The strongest signal is `run-pass`: the program must compile and execute successfully under compiletest.
