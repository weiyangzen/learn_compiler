# Research: sources/rust/compiler/rustc_target/src/callconv/nvptx64.rs

## Purpose
Implements NVPTX64 function and kernel ABI classification, including aggregate casting by alignment and special `extern "ptx-kernel"`/GPU kernel argument handling.

## Important APIs/Data Structures
- `classify_aggregate`: casts aggregates to a register type selected by ABI alignment, using a prefixed cast for single-unit aggregates.
- `classify_ret` and `classify_arg`: normal function ABI classification.
- `classify_arg_kernel`: kernel argument coercion for non-primitive modes.
- `compute_abi_info` and `compute_ptx_kernel_abi_info`: entry points for normal and kernel ABIs.

## Control Flow
Normal returns classify sized aggregates or extend sub-32-bit scalars. Normal arguments honor `pass_indirectly_in_non_rustic_abis`, classify sized aggregates, or extend small scalars. Kernel ABI rejects non-unit/non-never returns by panic and classifies each non-ignored argument into alignment-based integer arrays or direct primitives.

## Dependencies
Uses `rustc_abi::{HasDataLayout, Reg, Size, TyAbiInterface}` and shared `ArgAbi`, `CastTarget`, `FnAbi`, and `Uniform`.

## Integration Points
`callconv/mod.rs` calls `compute_ptx_kernel_abi_info` for `ExternAbi::PtxKernel` and `GpuKernel`, otherwise `compute_abi_info` for `Arch::Nvptx64`.

## Risks
Kernel argument validation is partly commented out, so unsupported type shapes may pass farther than intended. Aggregate representation is alignment-driven and depends on backend expectations for PTX parameter lowering.

## Test/Build Signals
Tests should cover kernel return rejection, single-unit aggregate prefixed casts, multi-unit aggregate uniform casts, small scalar extension, and normal versus kernel ABI differences.
