# Research: sources/rust/tests/assembly-llvm/x86_64-fortanix-unknown-sgx-lvi-inline-assembly.rs

## Purpose

`sources/rust/tests/assembly-llvm/x86_64-fortanix-unknown-sgx-lvi-inline-assembly.rs` is a assembly-output compiletest fixture. Test LVI load hardening on SGX inline assembly code It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `get`, `myret`. Constants/statics: `u64`. Imports/includes: `minicore::*`, `minicore`. Crate attributes/features: `feature(no_core, lang_items, f16)`, `crate_type = "lib"`, `no_core`. The file carries 7 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `get`, `movq`, `lfence`, `myret`, `shlq`, `retq`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `get`, `myret`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore::*`, `minicore`; the compiletest-provided `minicore` crate; Rust inline/global assembly support; LLVM target components `x86`; targets `x86_64-fortanix-unknown-sgx`.

## Integration Points

It integrates with the Rust compiletest suite as a assembly comparison case. The symbols `get`, `myret` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: assembly text is sensitive to LLVM instruction selection, register allocation, and target syntax changes; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `add-minicore`; `assembly-output: emit-asm`; `compile-flags: --target x86_64-fortanix-unknown-sgx`; `needs-llvm-components: x86`. The file carries 7 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `get`, `movq`, `lfence`, `myret`, `shlq`, `retq`. Expected signal is successful rustc assembly emission followed by FileCheck matching on target assembly.
