# Research: sources/rust/tests/assembly-llvm/x86-return-float.rs

## Purpose

`sources/rust/tests/assembly-llvm/x86-return-float.rs` is a assembly-output compiletest fixture. FIXME(#114479): LLVM miscompiles loading and storing `f32` and `f64` when SSE is disabled. (As of #136758, this test cross-compiles to selected i686 targets only, which have SSE.) Force frame pointers to make ASM more consistent between targets At opt-level=3, LLVM can merge two movss into one movsd, and we aren't testing for that. Tests that returning `f32` and `f64` with the "Rust" ABI on 32-bit x86 doesn't use the x87 floating point stack, as loading and storing `f32`s and `f64`s to and from the x87 stack. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `return_f32`, `return_f64`, `return_f32_f32`, `return_f64_f64`, `return_f32_f64`, `return_f64_f32`, `return_f32_other`, `return_f64_other`, `return_other_f32`, `return_other_f64`, `call_f32`, `get_f32`, `call_f64`, `get_f64`, `call_f32_f32`, `get_f32_f32`, `call_f64_f64`, `get_f64_f64`, and 14 more. Imports/includes: `minicore::*`, `minicore`. Crate attributes/features: `crate_type = "lib"`, `feature(f16, f128)`, `feature(no_core)`, `no_core`. The file carries 127 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `return_f32`, `movss`, `popl`, `retl`, `return_f64`, `movsd`, `return_f32_f32`, `movl`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `return_f32`, `return_f64`, `return_f32_f32`, `return_f64_f64`, `return_f32_f64`, `return_f64_f32`, `return_f32_other`, `return_f64_other`, `return_other_f32`, `return_other_f64`, `call_f32`, `get_f32`, `call_f64`, `get_f64`, and 18 more; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore::*`, `minicore`; the compiletest-provided `minicore` crate; LLVM target components `x86`; targets `i686-unknown-linux-gnu`, `i686-pc-windows-msvc`.

## Integration Points

It integrates with the Rust compiletest suite as a assembly comparison case. The symbols `return_f32`, `return_f64`, `return_f32_f32`, `return_f64_f64`, `return_f32_f64`, `return_f64_f32` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: assembly text is sensitive to LLVM instruction selection, register allocation, and target syntax changes; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally; negative checks can miss regressions if nearby positive anchors are renamed or removed.

## Test/Build Signals

Compiletest directives include: `assembly-output: emit-asm`; `compile-flags: -C force-frame-pointers`; `compile-flags: -Copt-level=2`; `filecheck-flags: --implicit-check-not fld --implicit-check-not fst`; `revisions: linux win`; `add-minicore`; `[linux] needs-llvm-components: x86`; `[win] needs-llvm-components: x86`; `[linux] compile-flags: --target i686-unknown-linux-gnu`; `[win] compile-flags: --target i686-pc-windows-msvc`. The file carries 127 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `return_f32`, `movss`, `popl`, `retl`, `return_f64`, `movsd`, `return_f32_f32`, `movl`. Expected signal is successful rustc assembly emission followed by FileCheck matching on target assembly.
