# Research: sources/rust/tests/codegen-llvm/gpu_offload/gpu_host.rs

## Purpose

`sources/rust/tests/codegen-llvm/gpu_offload/gpu_host.rs` is a Rust `codegen-llvm` test for GPU/offload LLVM lowering, target entry metadata, kernel ABI, and host/device boundary generation. Local comments add context: This test is verifying that we generate __tgt_target_data_*_mapper before and after a call to __tgt_target_kernel, and initialize all needed variables. It also verifies some related globals. It is driven by compile flags `-Zoffload=Test -Zunstable-options -C opt-level=3  -Clto=fat`; constraints `no-prefer-dynamic`; `needs-offload`.

## Important APIs and Data Structures

Crate attributes: `feature(rustc_attrs)`, `feature(core_intrinsics)`, `no_main`. Declared items: `fn main`, `fn kernel_1`, `fn _kernel_1`. Checked LLVM symbols include `anon.`, `.omp_offloading.descriptor`, `llvm.global_ctors`, `.omp_offloading.descriptor_reg`, `.offload_sizes.`, `.offload_maptypes.`, `.`, `.offloading.entry_name.`, `.offloading.entry.`, `__tgt_target_kernel`, `main`, `__tgt_target_data_begin_mapper`, `llvm.memset.p0.i64`, `__tgt_target_data_end_mapper`, plus 5 more. The test contains 71 FileCheck directives (CHECK-NEXT: 48, CHECK: 11, CHECK-DAG: 9, CHECK-LABEL: 3).

## Control Flow

The harness compiles exported or internal functions such as `main`, `kernel_1`, `_kernel_1`. Notable control-flow constructs or call sites include `for`, `offload`. The surrounding `CHECK` comments constrain the generated LLVM IR rather than runtime output.

## Dependencies

FileCheck directives embedded in comments rustc compile flags: -Zoffload=Test -Zunstable-options -C opt-level=3  -Clto=fat unstable feature gates: rustc_attrs, core_intrinsics compiler intrinsic declarations from `core`/`std` LLVM/OpenMP offload runtime ABI symbols

## Integration Points

The file integrates with the Rust compiler `tests/codegen-llvm` suite, where comments are consumed by the compiletest/FileCheck pipeline to compare generated LLVM IR. It includes an entry-point path so host/runtime setup or whole-program instrumentation can be checked.

## Risks

IR checks are sensitive to LLVM textual spelling, attribute ordering, and optimizer pipeline changes. High optimization settings make the assertions dependent on successful canonicalization and inlining choices. GPU/offload tests are sensitive to target availability, OpenMP runtime ABI names, and host/device split details. Target-specific ABI assumptions mean the file must stay aligned with platform data layouts and test constraints.

## Test and Build Signals

Harness directives: `compile-flags: -Zoffload=Test -Zunstable-options -C opt-level=3  -Clto=fat`; `no-prefer-dynamic`; `needs-offload`. FileCheck validates 71 expected IR patterns; representative prefixes are `CHECK`, `CHECK-DAG`, `CHECK-LABEL`, `CHECK-NEXT`. A useful local signal is running the rustc codegen test for this exact file rather than broad project test suites.
