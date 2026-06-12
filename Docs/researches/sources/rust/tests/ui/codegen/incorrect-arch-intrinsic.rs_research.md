# Research: sources/rust/tests/ui/codegen/incorrect-arch-intrinsic.rs

## Purpose
This source is a focused Rust UI regression for rustc code generation and backend regression behavior. It targets incorrect arch intrinsic, using a reduced crate so rustc reaches the relevant language, diagnostic, or backend path without unrelated project context.

## Important APIs/Data Structures
Functions: `foo`, `main`. Compiler-facing constructs include `LLVM option, intrinsic, or miscompile coverage`, `compiler/LLVM intrinsic validation`, `ABI lowering`. Extern ABIs present: `unadjusted`. Enabled unstable features: `link_llvm_intrinsics`, `abi_unadjusted`.

## Control Flow
The test enters through `main`; then drives rustc far enough to monomorphize and/or lower the crate to backend codegen artifacts; then expects 1 error annotation(s) and 0 warning annotation(s) to match rustc output.

## Dependencies
Feature gates: `link_llvm_intrinsics`, `abi_unadjusted`. Unsafe-sensitive code appears 1 time(s).

## Integration Points
This file integrates with Rust compiletest as a UI fixture for rustc code generation and backend regression behavior. Compiletest directives steer the harness with `ignore-s390x`, `normalize-stderr: "target arch `(.*)`" -> "target arch `TARGET_ARCH`"`, `ignore-backends: gcc`. Backend integration includes monomorphization, layout/ABI selection, LLVM lowering, and target-option validation where requested by directives.

## Risks
Expected diagnostics are span- and wording-sensitive; unrelated inference or suggestion changes can require `.stderr` updates. The test uses unstable features, so parser or gate changes can move failures earlier than the intended behavior. Codegen tests can be target-, optimization-, and LLVM-version-sensitive, especially when checking miscompiles, ABI layout, or backend flags.

## Test/Build Signals
Inline annotations request 1 error(s), 0 warning(s), and 0 note/help marker(s).
