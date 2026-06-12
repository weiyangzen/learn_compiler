# Research: sources/rust/tests/ui/codegen/target-cpus.rs

## Purpose
This source is a focused Rust UI regression for rustc code generation and backend regression behavior. It targets target cpus, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
The file is intentionally small and exposes behavior through crate-level statements, expressions, or compile-fail annotations rather than named APIs. Compiler-facing constructs include `LLVM option, intrinsic, or miscompile coverage`, `target CPU option handling`.

## Control Flow
The test enters through crate-level parsing/type checking; then drives rustc far enough to monomorphize and/or lower the crate to backend codegen artifacts; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for rustc code generation and backend regression behavior. Compiletest directives steer the harness with `needs-llvm-components: webassembly`, `compile-flags: --print=target-cpus --target=wasm32-unknown-unknown`, `check-pass`, `normalize-stdout: "(?m)^ *lime1\n" -> ""`, `ignore-backends: gcc`. Backend integration includes monomorphization, layout/ABI selection, LLVM lowering, and target-option validation where requested by directives.

## Risks
Codegen tests can be target-, optimization-, and LLVM-version-sensitive, especially when checking miscompiles, ABI layout, or backend flags.

## Test/Build Signals
`check-pass` indicates the file should type-check without diagnostics. Compile flags from directives are `compile-flags: --print=target-cpus --target=wasm32-unknown-unknown`.
