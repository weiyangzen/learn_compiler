# Research: sources/rust/tests/ui/codegen/normalization-overflow/recursion-issue-95134.rs

## Purpose
This source is a focused Rust UI regression for rustc code generation and backend regression behavior. It targets recursion issue regression for issue 95134, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `encode_num`, `main`. Types/traits: `ExampleWriter`, `EmptyWriter`, `Error`. Impl blocks cover `ExampleWriter for &'a mut T`, `ExampleWriter for EmptyWriter`. Compiler-facing constructs include `overflow or recursion guard`.

## Control Flow
The test enters through `main`; then drives rustc far enough to monomorphize and/or lower the crate to backend codegen artifacts; then expects 1 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for rustc code generation and backend regression behavior. Compiletest directives steer the harness with `compile-flags: -Copt-level=0`. Backend integration includes monomorphization, layout/ABI selection, LLVM lowering, and target-option validation where requested by directives.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. Codegen tests can be target-, optimization-, and LLVM-version-sensitive, especially when checking miscompiles, ABI layout, or backend flags.

## Test/Build Signals
Compile flags from directives are `compile-flags: -Copt-level=0`. Inline annotations request 1 error(s), 0 warning(s), and 0 note/help marker(s).
