# Research: sources/rust/tests/ui/codegen/init-large-type.rs

## Purpose
This source is a focused Rust UI regression for rustc code generation and backend regression behavior. It targets init large type, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `main`. Constants/statics: `SIZE`. Compiler-facing constructs include `LLVM option, intrinsic, or miscompile coverage`, `compiler/LLVM intrinsic validation`, `overflow or recursion guard`, `stack size/coloring behavior`. It contains about 1 closure expression(s), which are the main behavioral data structures for capture and call-trait inference. Enabled unstable features: `intrinsics`.

## Control Flow
The test enters through `main`; then builds closure values, applies expected type or trait obligations, and then calls or stores them to force inference; then drives rustc far enough to monomorphize and/or lower the crate to backend codegen artifacts; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
Imports: `std::{mem, thread}`. Feature gates: `intrinsics`. Unsafe-sensitive code appears 1 time(s).

## Integration Points
This file integrates with Rust compiletest as a UI fixture for rustc code generation and backend regression behavior. Compiletest directives steer the harness with `compile-flags: -O`, `run-pass`, `needs-threads`. Backend integration includes monomorphization, layout/ABI selection, LLVM lowering, and target-option validation where requested by directives.

## Risks
The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Closure tests are sensitive to capture precision, last-use analysis, auto-trait derivation, and the selected call trait. Codegen tests can be target-, optimization-, and LLVM-version-sensitive, especially when checking miscompiles, ABI layout, or backend flags.

## Test/Build Signals
The strongest signal is `run-pass`: the program must compile and execute successfully under compiletest. Compile flags from directives are `compile-flags: -O`.
