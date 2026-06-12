# Research: sources/rust/tests/ui/codegen/msvc-opt-level-z-no-corruption.rs

## Purpose
This source is a focused Rust UI regression for rustc code generation and backend regression behavior. It targets msvc opt level z no corruption, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `foo`, `bar`, `main`. Compiler-facing constructs include `LLVM option, intrinsic, or miscompile coverage`. Enabled unstable features: `test`.

## Control Flow
The test enters through `main`; then drives rustc far enough to monomorphize and/or lower the crate to backend codegen artifacts; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
External crates: `test`. Feature gates: `test`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for rustc code generation and backend regression behavior. Compiletest directives steer the harness with `ignore-cross-compile`, `only-windows`, `run-pass`, `compile-flags: -C opt-level=z`. Backend integration includes monomorphization, layout/ABI selection, LLVM lowering, and target-option validation where requested by directives.

## Risks
The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Codegen tests can be target-, optimization-, and LLVM-version-sensitive, especially when checking miscompiles, ABI layout, or backend flags.

## Test/Build Signals
The strongest signal is `run-pass`: the program must compile and execute successfully under compiletest. Compile flags from directives are `compile-flags: -C opt-level=z`.
