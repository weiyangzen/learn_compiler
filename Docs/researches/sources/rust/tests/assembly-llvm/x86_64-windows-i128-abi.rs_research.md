# Research: sources/rust/tests/assembly-llvm/x86_64-windows-i128-abi.rs

## Purpose

`sources/rust/tests/assembly-llvm/x86_64-windows-i128-abi.rs` is a assembly-output compiletest fixture. Hardfloat targets return via xmm0, softfloat targets via rax and rdx. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `ret_i128`. Imports/includes: `minicore::*`, `minicore`. Crate attributes/features: `feature(no_core)`, `no_core`, `crate_type = "lib"`. The file carries 2 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NEXT`; notable checked labels/symbols `ret_i128`, `retq`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `ret_i128`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore::*`, `minicore`; the compiletest-provided `minicore` crate; LLVM target components `x86`; targets `x86_64-pc-windows-msvc`, `x86_64-unknown-uefi`.

## Integration Points

It integrates with the Rust compiletest suite as a assembly comparison case. The symbols `ret_i128` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: assembly text is sensitive to LLVM instruction selection, register allocation, and target syntax changes; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `assembly-output: emit-asm`; `add-minicore`; `revisions: msvc softfloat`; `compile-flags: -Copt-level=3`; `[msvc] compile-flags: --target x86_64-pc-windows-msvc`; `[msvc] needs-llvm-components: x86`; `[softfloat] compile-flags: --target x86_64-unknown-uefi`; `[softfloat] needs-llvm-components: x86`. The file carries 2 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK-NEXT`; notable checked labels/symbols `ret_i128`, `retq`. Expected signal is successful rustc assembly emission followed by FileCheck matching on target assembly.
