# Research: sources/rust/tests/ui/codegen/mono-impossible-drop.rs

## Purpose
This source is a focused Rust UI regression for rustc code generation and backend regression behavior. It targets mono impossible drop, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Types/traits: `Foo`, `Bar`, `Baz`, `Assoc`. Compiler-facing constructs include `drop glue generation`, `monomorphization collection`. Enabled unstable features: `trivial_bounds`.

## Control Flow
The test enters through crate-level parsing/type checking; then drives rustc far enough to monomorphize and/or lower the crate to backend codegen artifacts; then expects successful compilation or execution rather than a diagnostic failure.

## Dependencies
Feature gates: `trivial_bounds`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for rustc code generation and backend regression behavior. Compiletest directives steer the harness with `revisions: current next`, `ignore-compare-mode-next-solver (explicit revisions)`, `[next] compile-flags: -Znext-solver`, `compile-flags: -Clink-dead-code=on --crate-type=lib`, `build-pass`. Backend integration includes monomorphization, layout/ABI selection, LLVM lowering, and target-option validation where requested by directives.

## Risks
The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Codegen tests can be target-, optimization-, and LLVM-version-sensitive, especially when checking miscompiles, ABI layout, or backend flags.

## Test/Build Signals
`build-pass` indicates successful compilation/codegen is required, not just type checking. Compile flags from directives are `[next] compile-flags: -Znext-solver`, `compile-flags: -Clink-dead-code=on --crate-type=lib`.
