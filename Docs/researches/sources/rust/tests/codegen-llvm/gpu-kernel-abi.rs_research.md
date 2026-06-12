# Research: sources/rust/tests/codegen-llvm/gpu-kernel-abi.rs

## Purpose

`sources/rust/tests/codegen-llvm/gpu-kernel-abi.rs` is a Rust `codegen-llvm` test for GPU/offload LLVM lowering, target entry metadata, kernel ABI, and host/device boundary generation. Local comments add context: Checks that the gpu-kernel calling convention correctly translates to LLVM calling conventions. amdgpu: define amdgpu_kernel void @fun(i32 It is driven by revisions `amdgpu nvptx`.

## Important APIs and Data Structures

Crate attributes: `feature(no_core, lang_items, abi_gpu_kernel)`, `no_core`. Declared items: `fn fun`. Imports: `use minicore::*`.

## Control Flow

The harness compiles exported or internal functions such as `fun`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

unstable feature gates: no_core, lang_items, abi_gpu_kernel imports: `use minicore::*`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR.

## Risks

GPU/offload tests are sensitive to target availability, OpenMP runtime ABI names, and host/device split details. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `add-minicore`; `revisions: amdgpu nvptx`; `[amdgpu] compile-flags: --crate-type=rlib --target=amdgcn-amd-amdhsa -Ctarget-cpu=gfx900`; `[amdgpu] needs-llvm-components: amdgpu`; `[nvptx] compile-flags: --crate-type=rlib --target=nvptx64-nvidia-cuda`; `[nvptx] needs-llvm-components: nvptx`. The lack of explicit FileCheck patterns means the main signal is successful compilation under the declared harness settings. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
