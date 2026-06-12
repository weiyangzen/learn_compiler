# Research: sources/rust/tests/assembly-llvm/x86_64-fortanix-unknown-sgx-lvi-generic-load.rs

## Purpose

`sources/rust/tests/assembly-llvm/x86_64-fortanix-unknown-sgx-lvi-generic-load.rs` is a assembly-output compiletest fixture. Test LVI load hardening on SGX enclave code, specifically that `ret` is rewritten. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `dereference`. Imports/includes: `minicore::*`, `minicore`. Crate attributes/features: `feature(no_core, lang_items, f16)`, `crate_type = "lib"`, `no_core`. The file carries 6 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `dereference`, `lfence`, `mov`, `popq`, `jmpq`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `dereference`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore::*`, `minicore`; the compiletest-provided `minicore` crate; LLVM target components `x86`; targets `x86_64-fortanix-unknown-sgx`.

## Integration Points

It integrates with the Rust compiletest suite as a assembly comparison case. The symbols `dereference` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: assembly text is sensitive to LLVM instruction selection, register allocation, and target syntax changes; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `add-minicore`; `assembly-output: emit-asm`; `compile-flags: --target x86_64-fortanix-unknown-sgx -Copt-level=0`; `needs-llvm-components: x86`. The file carries 6 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `dereference`, `lfence`, `mov`, `popq`, `jmpq`. Expected signal is successful rustc assembly emission followed by FileCheck matching on target assembly.
