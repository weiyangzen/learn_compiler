# Research: sources/rust/tests/ui/codegen/ref-dyn-trait-in-structs-and-enums.rs

## Purpose
This source is a focused Rust UI regression for rustc code generation and backend regression behavior. It targets ref dyn trait in structs and enums, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `dummy`, `enum_dyn_trait`, `named_option_dyn_trait`, `unnamed_option_dyn_trait`, `main`. Types/traits: `MyTrait`, `EnumRefDynTrait`, `Enum`, `RefDynTraitNamed`, `RefDynTraitUnnamed`. Impl blocks cover `MyTrait for isize`. Compiler-facing constructs include `LLVM option, intrinsic, or miscompile coverage`.

## Control Flow
The test enters through `main`; then drives rustc far enough to monomorphize and/or lower the crate to backend codegen artifacts; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for rustc code generation and backend regression behavior. Compiletest directives steer the harness with `build-pass`. Backend integration includes monomorphization, layout/ABI selection, LLVM lowering, and target-option validation where requested by directives.

## Risks
Codegen tests can be target-, optimization-, and LLVM-version-sensitive, especially when checking miscompiles, ABI layout, or backend flags.

## Test/Build Signals
`build-pass` indicates successful compilation/codegen is required, not just type checking.
