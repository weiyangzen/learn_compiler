# Research: sources/rust/tests/codegen-llvm/amdgpu-addrspacecast.rs

## Purpose

`sources/rust/tests/codegen-llvm/amdgpu-addrspacecast.rs` is a LLVM IR codegen compiletest fixture. Check that pointers are casted to addrspace(0) before they are used Make sure that on LLVM 22, the alloca is passed directly to the lifetime intrinsics, not the addrspacecast. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `ref_of_local`, `ref_of_global`. Constants/statics: `I`. Imports/includes: `minicore`. Crate attributes/features: `feature(no_core)`, `no_core`. The file carries 8 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `LLVM22`; notable checked labels/symbols `ref_of_local`, `call`, `ref_of_global`, `addrspacecast`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `ref_of_local`, `ref_of_global`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore`; the compiletest-provided `minicore` crate; LLVM target components `amdgpu`; targets `amdgcn-amd-amdhsa`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `ref_of_local`, `ref_of_global` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions.

## Test/Build Signals

Compiletest directives include: `compile-flags: --crate-type=rlib --target=amdgcn-amd-amdhsa -Ctarget-cpu=gfx900 -O`; `needs-llvm-components: amdgpu`; `add-minicore`; `revisions: LLVM21 LLVM22`; `[LLVM21] max-llvm-major-version: 21`; `[LLVM22] min-llvm-version: 22`. The file carries 8 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `LLVM22`; notable checked labels/symbols `ref_of_local`, `call`, `ref_of_global`, `addrspacecast`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
