# Research: sources/rust/tests/ui/codegen/auxiliary/issue-97708-aux.rs

## Purpose
This source is a focused Rust UI regression for rustc code generation and backend regression behavior. It targets issue aux regression for issue 97708, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `new_stub`, `nop`, `nop_deallocate`, `new`. Types/traits: `TaskRef`, `Header`, `Vtable`, `TaskStub`. Constants/statics: `Vtable`, `fn`. Impl blocks cover `Header`, `TaskStub`. Compiler-facing constructs include `layout and ABI representation`.

## Control Flow
The test enters through `new_stub`; then drives rustc far enough to monomorphize and/or lower the crate to backend codegen artifacts; then relies on the UI harness to compare the observed compiler output with checked-in expectations.

## Dependencies
Imports: `std::{ptr::NonNull, task::Poll}`. Unsafe-sensitive code appears 4 time(s).

## Integration Points
This file integrates with Rust compiletest as a UI fixture for rustc code generation and backend regression behavior. Backend integration includes monomorphization, layout/ABI selection, LLVM lowering, and target-option validation where requested by directives.

## Risks
Codegen tests can be target-, optimization-, and LLVM-version-sensitive, especially when checking miscompiles, ABI layout, or backend flags.

## Test/Build Signals
The expected signal is stable compiletest output for this UI fixture, including success or diagnostics captured by the harness.
