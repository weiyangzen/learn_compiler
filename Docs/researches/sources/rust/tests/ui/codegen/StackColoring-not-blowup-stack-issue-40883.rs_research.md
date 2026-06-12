# Research: sources/rust/tests/ui/codegen/StackColoring-not-blowup-stack-issue-40883.rs

## Purpose
This source is a focused Rust UI regression for rustc code generation and backend regression behavior. It targets StackColoring not blowup stack issue regression for issue 40883, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `meal`, `push`, `supersize_me`, `verify_stack_usage`, `main`. Types/traits: `Big`. Compiler-facing constructs include `panic runtime or handler path`, `drop glue generation`, `stack size/coloring behavior`. Enabled unstable features: `test`.

## Control Flow
The test enters through `main`; then drives rustc far enough to monomorphize and/or lower the crate to backend codegen artifacts; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
Imports: `std::mem`. External crates: `test`. Feature gates: `test`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for rustc code generation and backend regression behavior. Compiletest directives steer the harness with `run-pass`, `ignore-backends: gcc`. Backend integration includes monomorphization, layout/ABI selection, LLVM lowering, and target-option validation where requested by directives.

## Risks
The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Codegen tests can be target-, optimization-, and LLVM-version-sensitive, especially when checking miscompiles, ABI layout, or backend flags.

## Test/Build Signals
The strongest signal is `run-pass`: the program must compile and execute successfully under compiletest.
