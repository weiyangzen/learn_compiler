# Research: sources/rust/tests/ui/feature-gates/feature-gate-abi_gpu_kernel.rs

## Purpose
This UI test verifies that the `no_core` language feature or attribute remains unavailable without the proper feature gate and emits the expected diagnostics.

## Important APIs and Data Structures
structs: S; traits: Tr; impls: Tr for S, S; functions: f1, m1, dm1, im1; types: A1; attributes: feature(no_core, lang_items), no_core

## Control Flow
top-level functions provide isolated compile-time fixtures rather than a complex runtime path; inline diagnostic comments identify the intended failure points

## Dependencies
extern crates minicore; imports minicore::*; core/no_core surface; foreign ABI blocks gpu-kernel

## Integration Points
compiled by the Rust UI test harness from `sources/rust/tests/ui/feature-gates/feature-gate-abi_gpu_kernel.rs`; revision matrix HOST AMDGPU NVPTX

## Risks
gate-name drift can make the test stale when a feature is stabilized, renamed, removed, or moved behind a different internal gate; diagnostic wording/span changes can require baseline updates even when compiler behavior remains correct; target ABI or linker differences can affect portability of the scenario; cfg and target filtering must stay aligned with supported platforms

## Test and Build Signals
compile flags: --crate-type=rlib, --target amdgcn-amd-amdhsa -Ctarget-cpu=gfx1100, --target nvptx64-nvidia-cuda; target/test filters: //@[AMDGPU] needs-llvm-components: amdgpu, //@[NVPTX] needs-llvm-components: nvptx, //@ ignore-backends: gcc; expected diagnostics are encoded inline (7 diagnostic marker(s))

Notable harness directives: //@ revisions: HOST AMDGPU NVPTX; //@ add-minicore; //@ compile-flags: --crate-type=rlib; //@[AMDGPU] compile-flags: --target amdgcn-amd-amdhsa -Ctarget-cpu=gfx1100; //@[AMDGPU] needs-llvm-components: amdgpu; //@[NVPTX]  compile-flags: --target nvptx64-nvidia-cuda; //@[NVPTX] needs-llvm-components: nvptx; //@ ignore-backends: gcc

Feature attributes under test or enabled for setup: no_core, lang_items

Representative diagnostic markers: //~ ERROR "gpu-kernel" ABI is experimental and subject to change
