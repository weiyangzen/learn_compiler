# Research: sources/rust/tests/codegen-llvm/amdgpu-dispatch-ptr.rs

## Purpose

`sources/rust/tests/codegen-llvm/amdgpu-dispatch-ptr.rs` is a LLVM IR codegen compiletest fixture. Tests the amdgpu_dispatch_ptr intrinsic. It is scoped by compiletest metadata rather than by a standalone Cargo manifest.

## Important APIs/Data Structures

Functions/entry points: `amdgpu_dispatch_ptr`, `get_dispatch_data`. Types/data structures: `struct DispatchPacket`. Constants/statics: `DispatchPacket`, `_`. Imports/includes: `minicore`. Crate attributes/features: `feature(intrinsics, no_core, rustc_attrs)`, `no_core`. The file carries 3 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `get_dispatch_data`.

## Control Flow

Compiletest asks rustc to compile the crate, then FileCheck scans the emitted output. Within the source, the main callable anchors are `amdgpu_dispatch_ptr`, `get_dispatch_data`; most bodies are intentionally small so backend ABI, attribute, or instruction choices dominate the output.

## Dependencies

Dependencies are imports/includes `minicore`; the compiletest-provided `minicore` crate; LLVM target components `amdgpu`; targets `amdgcn-amd-amdhsa`.

## Integration Points

It integrates with the Rust compiletest suite as a LLVM IR comparison case. The symbols `amdgpu_dispatch_ptr`, `get_dispatch_data` provide stable anchors for FileCheck, ABI lowering, optimizer, backend, or dependent-test behavior.

## Risks

Key risks: LLVM IR patterns can drift when attributes, ABI lowering, or optimization passes change; target-specific assumptions must stay aligned with the declared compiletest revisions; unsafe, FFI, or assembly snippets may encode ABI details that are easy to weaken accidentally.

## Test/Build Signals

Compiletest directives include: `compile-flags: --crate-type=rlib --target amdgcn-amd-amdhsa -Ctarget-cpu=gfx900`; `needs-llvm-components: amdgpu`; `add-minicore`. The file carries 3 FileCheck-style expectation lines; prefixes `CHECK-LABEL`, `CHECK`, `CHECK-NEXT`; notable checked labels/symbols `get_dispatch_data`. Expected signal is successful rustc LLVM IR emission followed by FileCheck matching on IR attributes, calls, layouts, or instructions.
