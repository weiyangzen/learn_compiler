# Research: sources/rust/tests/ui/codegen/subtyping-enforces-type-equality.rs

## Purpose
This source is a focused Rust UI regression for rustc code generation and backend regression behavior. It targets subtyping enforces type equality, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`, `wrapper_call`, `handler`, `f`, `call`, `acquire`. Types/traits: `Handler`, `Acquire`, `BoxFuture`, `Future`, `Connection`. Impl blocks cover `Handler)`, `Acquire<'a>)`, `Acquire<'a> for &'a ()`. Compiler-facing constructs include ordinary Rust expressions plus compiletest annotations.

## Control Flow
The test enters through `main`; then drives rustc far enough to monomorphize and/or lower the crate to backend codegen artifacts; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
Imports: `std::future::Future`, `std::pin::Pin`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for rustc code generation and backend regression behavior. Compiletest directives steer the harness with `build-pass`, `edition:2021`. Backend integration includes monomorphization, layout/ABI selection, LLVM lowering, and target-option validation where requested by directives.

## Risks
Codegen tests can be target-, optimization-, and LLVM-version-sensitive, especially when checking miscompiles, ABI layout, or backend flags.

## Test/Build Signals
`build-pass` indicates successful compilation/codegen is required, not just type checking.
