# Research: sources/rust/tests/codegen-llvm/gpu_offload/slice_host.rs

## Purpose

`sources/rust/tests/codegen-llvm/gpu_offload/slice_host.rs` is a Rust `codegen-llvm` test for GPU/offload LLVM lowering, target entry metadata, kernel ABI, and host/device boundary generation. Local comments add context: This test verifies that offload is properly handling slices passing them properly to the device It is driven by compile flags `-Zoffload=Test -Zunstable-options -C opt-level=1 -Clto=fat`; constraints `no-prefer-dynamic`; `needs-offload`.

## Important APIs and Data Structures

Crate attributes: `feature(abi_gpu_kernel)`, `feature(rustc_attrs)`, `feature(core_intrinsics)`, `no_main`. Declared items: `fn main`, `fn foo`. Checked LLVM symbols include `anon.`, `.offload_sizes.`, `.offload_maptypes.`, `main`, `llvm.memcpy.p0.p0.i64`, `.offload_sizes.foo`, `__tgt_target_data_begin_mapper`, `__tgt_target_kernel`, `.foo.region_id`, `__tgt_target_data_end_mapper`. The test contains 12 FileCheck directives (CHECK: 7, CHECK-DAG: 4, CHECK-NEXT: 1).

## Control Flow

The harness compiles exported or internal functions such as `main`, `foo`. Notable control-flow constructs or call sites include `unsafe`, `offload`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Zoffload=Test -Zunstable-options -C opt-level=1 -Clto=fat unstable feature gates: abi_gpu_kernel, rustc_attrs, core_intrinsics compiler intrinsic declarations from `core`/`std` LLVM/OpenMP offload runtime ABI symbols

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It includes an entry-point path so host/runtime setup or whole-program instrumentation can be checked.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. GPU/offload tests are sensitive to target availability, OpenMP runtime ABI names, and host/device split details. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `compile-flags: -Zoffload=Test -Zunstable-options -C opt-level=1 -Clto=fat`; `no-prefer-dynamic`; `needs-offload`. FileCheck validates 12 expected IR patterns; representative prefixes are `CHECK`, `CHECK-DAG`, `CHECK-NEXT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
