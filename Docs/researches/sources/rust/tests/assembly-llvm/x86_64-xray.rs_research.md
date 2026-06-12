# Research: sources/rust/tests/assembly-llvm/x86_64-xray.rs

## Purpose

`sources/rust/tests/assembly-llvm/x86_64-xray.rs` is a assembly-output compiletest fixture. This fixture exercises Rust compiler code generation for x86 64 xray and checks the emitted output against stable patterns. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `xray_func`. Crate attributes/features: `crate_type = "lib"`. The file carries 4 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `xray_func`, `nop`, `ret`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `xray_func`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are LLVM target components `x86`; targets `x86_64-unknown-linux-gnu`, `x86_64-apple-darwin`.

## Integration Points

It integrates with the Rust compiletest suite as a assembly comparison case. The symbols `xray_func` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: assembly text is sensitive to LLVM instruction selection, register allocation, and target syntax changes; target-specific assumptions must stay aligned with the declared compiletest revisions.

## Test/Build Signals

Compiletest directives include: `assembly-output: emit-asm`; `compile-flags: -Zinstrument-xray=always -Cllvm-args=-x86-asm-syntax=intel`; `revisions: x86_64-linux`; `[x86_64-linux] compile-flags: --target=x86_64-unknown-linux-gnu`; `[x86_64-linux] needs-llvm-components: x86`; `[x86_64-linux] only-x86_64-unknown-linux-gnu`; `revisions: x86_64-darwin`; `[x86_64-darwin] compile-flags: --target=x86_64-apple-darwin`; `[x86_64-darwin] needs-llvm-components: x86`; `[x86_64-darwin] only-x86_64-apple-darwin`. The file carries 4 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `xray_func`, `nop`, `ret`. Expected signal is successful rustc assembly emission followed by FileCheck matching on target assembly.
