# Research: sources/rust/tests/ui/codegen/freeze-on-polymorphic-projection.rs

## Purpose
This source is a focused Rust UI regression for rustc code generation and backend regression behavior. It targets freeze on polymorphic projection, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `ice`. Types/traits: `Storage`, `MultipleStorage`, `Handle`. Impl blocks cover `Storage for S where S: MultipleStorage`. Compiler-facing constructs include ordinary Rust expressions plus compiletest annotations. Enabled unstable features: `specialization`.

## Control Flow
The test enters through `ice`; then drives rustc far enough to monomorphize and/or lower the crate to backend codegen artifacts; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
Feature gates: `specialization`. Unsafe-sensitive code appears 3 time(s).

## Integration Points
This file integrates with Rust compiletest as a UI fixture for rustc code generation and backend regression behavior. Compiletest directives steer the harness with `build-pass`, `compile-flags: -Copt-level=1 --crate-type=lib`. Backend integration includes monomorphization, layout/ABI selection, LLVM lowering, and target-option validation where requested by directives.

## Risks
The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Codegen tests can be target-, optimization-, and LLVM-version-sensitive, especially when checking miscompiles, ABI layout, or backend flags.

## Test/Build Signals
`build-pass` indicates successful compilation/codegen is required, not just type checking. Compile flags from directives are `compile-flags: -Copt-level=1 --crate-type=lib`.
