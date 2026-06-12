# Research: sources/rust/tests/codegen-llvm/gpu_offload/scalar_device.rs

## Purpose

`sources/rust/tests/codegen-llvm/gpu_offload/scalar_device.rs` is a Rust `codegen-llvm` test for GPU/offload LLVM lowering, target entry metadata, kernel ABI, and host/device boundary generation. Local comments add context: This test verifies that the offload intrinsic is properly handling scalar args on the device, replacing the args by i64 and then trunc and cast them to the original type It is driven by revisions `amdgpu nvptx`; constraints `no-prefer-dynamic`; `needs-offload`.

## Important APIs and Data Structures

Crate attributes: `feature(abi_gpu_kernel, rustc_attrs, no_core)`, `no_core`. The test contains 9 FileCheck directives (CHECK-NEXT: 7, CHECK: 2).

## Control Flow

The file is primarily declarative for the codegen harness, with little or no executable Rust control flow. Notable control-flow constructs or call sites include `unsafe`, `offload`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments unstable feature gates: abi_gpu_kernel, rustc_attrs, no_core LLVM/OpenMP offload runtime ABI symbols

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. The test depends on a specific optimization-pass shape, so unrelated pass-manager changes can alter the expected IR. GPU/offload tests are sensitive to target availability, OpenMP runtime ABI names, and host/device split details. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `add-minicore`; `revisions: amdgpu nvptx`; `[nvptx] compile-flags: -Copt-level=0 -Zunstable-options -Zoffload=Device --target nvptx64-nvidia-cuda --crate-type=rlib`; `[nvptx] needs-llvm-components: nvptx`; `[amdgpu] compile-flags: -Copt-level=0 -Zunstable-options -Zoffload=Device --target amdgcn-amd-amdhsa -Ctarget-cpu=gfx900 --crate-type=rlib`; `[amdgpu] needs-llvm-components: amdgpu`; `no-prefer-dynamic`; `needs-offload`. FileCheck validates 9 expected IR patterns; representative prefixes are `CHECK`, `CHECK-NEXT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
