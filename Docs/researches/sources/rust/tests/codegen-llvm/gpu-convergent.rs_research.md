# Research: sources/rust/tests/codegen-llvm/gpu-convergent.rs

## Purpose

`sources/rust/tests/codegen-llvm/gpu-convergent.rs` is a Rust `codegen-llvm` test for GPU/offload LLVM lowering, target entry metadata, kernel ABI, and host/device boundary generation. Local comments add context: Checks that when compiling for GPU targets, the convergent attribute is added to function declarations and definitions. It is driven by revisions `amdgpu nvptx`.

## Important APIs and Data Structures

Crate attributes: `feature(no_core, lang_items, abi_gpu_kernel)`, `no_core`. Declared items: `fn ext`, `fn fun`. Imports: `use minicore::*`. Checked LLVM symbols include `fun`, `ext`. The test contains 3 FileCheck directives (CHECK: 3).

## Control Flow

The harness compiles exported or internal functions such as `ext`, `fun`. Notable control-flow constructs or call sites include `for`, `unsafe`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments unstable feature gates: no_core, lang_items, abi_gpu_kernel imports: `use minicore::*`

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. GPU/offload tests are sensitive to target availability, OpenMP runtime ABI names, and host/device split details. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `add-minicore`; `revisions: amdgpu nvptx`; `[amdgpu] compile-flags: --crate-type=rlib --target=amdgcn-amd-amdhsa -Ctarget-cpu=gfx900`; `[amdgpu] needs-llvm-components: amdgpu`; `[nvptx] compile-flags: --crate-type=rlib --target=nvptx64-nvidia-cuda`; `[nvptx] needs-llvm-components: nvptx`. FileCheck validates 3 expected IR patterns; representative prefixes are `CHECK`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
