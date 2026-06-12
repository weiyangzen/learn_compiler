# Research: sources/rust/tests/ui/codegen/mismatched-data-layouts.rs

## Purpose
This source is a focused Rust UI regression for rustc code generation and backend regression behavior. It targets mismatched data layouts, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Types/traits: `PointeeSized`, `MetaSized`, `Sized`. Compiler-facing constructs include `LLVM option, intrinsic, or miscompile coverage`, `target data-layout validation`. Enabled unstable features: `lang_items`, `no_core`, `auto_traits`.

## Control Flow
The test enters through crate-level parsing/type checking; then drives rustc far enough to monomorphize and/or lower the crate to backend codegen artifacts; then expects 1 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Feature gates: `lang_items`, `no_core`, `auto_traits`.

## Integration Points
This file integrates with Rust compiletest as a UI fixture for rustc code generation and backend regression behavior. Compiletest directives steer the harness with `needs-llvm-components: x86`, `compile-flags: --crate-type=lib --target={{src-base}}/codegen/mismatched-data-layout.json -Z unstable-options`, `normalize-stderr: "`, `[A-Za-z0-9-:]*`" -> "`, `normalized data layout`"`, `normalize-stderr: "layout, `[A-Za-z0-9-:]*`" -> "layout, `normalized data layout`"`, `normalize-stderr: "`mismatched-data-layout-\d+`" -> "`mismatched-data-layout-<hash>`"`, `ignore-backends: gcc`. Backend integration includes monomorphization, layout/ABI selection, LLVM lowering, and target-option validation where requested by directives.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Codegen tests can be target-, optimization-, and LLVM-version-sensitive, especially when checking miscompiles, ABI layout, or backend flags.

## Test/Build Signals
Compile flags from directives are `compile-flags: --crate-type=lib --target={{src-base}}/codegen/mismatched-data-layout.json -Z unstable-options`. Inline annotations request 1 error(s), 0 warning(s), and 0 note/help marker(s).
