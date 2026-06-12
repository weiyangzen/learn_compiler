# Research: sources/rust/tests/codegen-llvm/gpu-launch-sized-workgroup-memory.rs

## Purpose

`sources/rust/tests/codegen-llvm/gpu-launch-sized-workgroup-memory.rs` is a Rust `codegen-llvm` test for GPU/offload LLVM lowering, target entry metadata, kernel ABI, and host/device boundary generation. Local comments add context: Checks that the GPU intrinsic to get launch-sized workgroup memory works and correctly aligns the `external addrspace(...) global`s over multiple calls. It is driven by compile flags `--crate-type=rlib -Copt-level=1`; revisions `amdgpu nvptx-pre-llvm-23 nvptx-post-llvm-23`.

## Important APIs and Data Structures

Crate attributes: `feature(intrinsics, no_core, rustc_attrs)`, `no_core`. Declared items: `fn gpu_launch_sized_workgroup_mem`, `fn fun`.

## Control Flow

The harness compiles exported or internal functions such as `gpu_launch_sized_workgroup_mem`, `fun`. The expected behavior is mostly expressed through signatures, attributes, and checked IR patterns. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

rustc compile flags: --crate-type=rlib -Copt-level=1 unstable feature gates: intrinsics, no_core, rustc_attrs

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR.

## Risks

GPU/offload tests are sensitive to target availability, OpenMP runtime ABI names, and host/device split details. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `revisions: amdgpu nvptx-pre-llvm-23 nvptx-post-llvm-23`; `compile-flags: --crate-type=rlib -Copt-level=1`; `[amdgpu] compile-flags: --target amdgcn-amd-amdhsa -Ctarget-cpu=gfx900`; `[amdgpu] needs-llvm-components: amdgpu`; `[nvptx-pre-llvm-23] compile-flags: --target nvptx64-nvidia-cuda`; `[nvptx-pre-llvm-23] needs-llvm-components: nvptx`; `[nvptx-pre-llvm-23] max-llvm-major-version: 22`; `[nvptx-post-llvm-23] compile-flags: --target nvptx64-nvidia-cuda`; `[nvptx-post-llvm-23] needs-llvm-components: nvptx`; `[nvptx-post-llvm-23] min-llvm-version: 23`; `add-minicore`. The lack of explicit FileCheck patterns means the main signal is successful compilation under the declared harness settings. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
