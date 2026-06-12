# Research: sources/rust/tests/ui/codegen/mono-impossible-2.rs

## Purpose
This source is a focused Rust UI regression for rustc code generation and backend regression behavior. It targets mono impossible regression for issue 2, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `visit`. Types/traits: `Visit`, `Array`, `Element`. Impl blocks cover `Visit for () where (): Array<Element = &'a ()>`, `Array for ()`. Compiler-facing constructs include `monomorphization collection`.

## Control Flow
The test enters through `visit`; then drives rustc far enough to monomorphize and/or lower the crate to backend codegen artifacts; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
No nonlocal Rust dependencies are visible; the file mainly depends on rustc, the standard/core prelude, and compiletest annotations.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for rustc code generation and backend regression behavior. Compiletest directives steer the harness with `compile-flags: --crate-type=lib -Clink-dead-code=on`, `build-pass`. Backend integration includes monomorphization, layout/ABI selection, LLVM lowering, and target-option validation where requested by directives.

## Risks
Codegen tests can be target-, optimization-, and LLVM-version-sensitive, especially when checking miscompiles, ABI layout, or backend flags.

## Test/Build Signals
`build-pass` indicates successful compilation/codegen is required, not just type checking. Compile flags from directives are `compile-flags: --crate-type=lib -Clink-dead-code=on`.
