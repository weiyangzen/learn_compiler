# Research: sources/rust/tests/ui/codegen/equal-pointers-unequal/exposed-provenance/segfault.rs

## Purpose
This source is a focused Rust UI regression for rustc code generation and backend regression behavior. It targets segfault, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`. Compiler-facing constructs include `panic runtime or handler path`, `pointer provenance`.

## Control Flow
The test enters through `main`; then drives rustc far enough to monomorphize and/or lower the crate to backend codegen artifacts; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
Imports: `std::{
    cell::{Ref, RefCell},
    ptr,
}`. Unsafe-sensitive code appears 1 time(s).

## Integration Points
This file integrates with Rust compiletest as a UI fixture for rustc code generation and backend regression behavior. Compiletest directives steer the harness with `known-bug: #107975`, `compile-flags: -Copt-level=2`, `run-pass`, `ignore-backends: gcc`. Backend integration includes monomorphization, layout/ABI selection, LLVM lowering, and target-option validation where requested by directives.

## Risks
Codegen tests can be target-, optimization-, and LLVM-version-sensitive, especially when checking miscompiles, ABI layout, or backend flags.

## Test/Build Signals
The strongest signal is `run-pass`: the program must compile and execute successfully under compiletest. Compile flags from directives are `compile-flags: -Copt-level=2`.
