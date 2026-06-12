# Research: sources/rust/tests/ui/codegen/no-mangle-on-panic-handler.rs

## Purpose
This source is a focused Rust UI regression for rustc code generation and backend regression behavior. It targets no mangle on panic handler, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `panic_fmt`. Compiler-facing constructs include `symbol export and monomorphization naming`, `panic runtime or handler path`.

## Control Flow
The test enters through `panic_fmt`; then drives rustc far enough to monomorphize and/or lower the crate to backend codegen artifacts; then expects 1 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Imports: `core::panic::PanicInfo`. Unsafe-sensitive code appears 2 time(s).

## Integration Points
This file integrates with Rust compiletest as a UI fixture for rustc code generation and backend regression behavior. Compiletest directives steer the harness with `edition:2024`. Backend integration includes monomorphization, layout/ABI selection, LLVM lowering, and target-option validation where requested by directives.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. Codegen tests can be target-, optimization-, and LLVM-version-sensitive, especially when checking miscompiles, ABI layout, or backend flags.

## Test/Build Signals
Inline annotations request 1 error(s), 0 warning(s), and 0 note/help marker(s).
