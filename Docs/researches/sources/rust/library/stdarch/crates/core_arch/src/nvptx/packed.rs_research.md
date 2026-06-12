# Research: sources/rust/library/stdarch/crates/core_arch/src/nvptx/packed.rs

## Purpose

`nvptx/packed.rs` implements NVPTX packed half-precision SIMD support. It defines the PTX `f16x2` vector type and exposes arithmetic and comparison-like operations that correspond to CUDA half2 intrinsics and PTX packed floating-point instructions.

## Important APIs and Data Structures

- `types!` defines `pub struct f16x2(2 x f16)`, a PTX-specific 32-bit vector made of two half-precision lanes.
- LLVM externs `llvm_f16x2_minimum` and `llvm_f16x2_maximum` bind to `llvm.minimum.v2f16` and `llvm.maximum.v2f16` for NaN-propagating min/max behavior.
- Public unstable functions include `f16x2_add`, `f16x2_sub`, `f16x2_mul`, `f16x2_fma`, `f16x2_neg`, `f16x2_min`, `f16x2_min_nan`, `f16x2_max`, and `f16x2_max_nan`.
- `crate::intrinsics::simd::*` supplies generic SIMD operations such as `simd_add`, `simd_sub`, `simd_mul`, `simd_fma`, `simd_neg`, `simd_minimum_number_nsz`, and `simd_maximum_number_nsz`.

## Control Flow

Each public function is a direct inline wrapper around a SIMD intrinsic or LLVM extern. `f16x2_add`, `sub`, `mul`, `fma`, and `neg` perform lane-wise arithmetic. `f16x2_min` and `f16x2_max` use non-NaN-propagating numeric min/max helpers, while `f16x2_min_nan` and `f16x2_max_nan` call LLVM's minimum/maximum intrinsics so NaNs pass through.

There is no branching or data-dependent Rust control flow in this file.

## Dependencies

- The `types!` macro and SIMD vector infrastructure are inherited from the surrounding stdarch/core architecture environment.
- `crate::intrinsics::simd::*` supplies generic vector arithmetic and floating-point min/max helpers.
- LLVM supplies `llvm.minimum.v2f16` and `llvm.maximum.v2f16`.
- The generated code depends on the NVPTX backend lowering the vector operations to PTX packed half instructions such as add, sub, mul, fma, neg, min, and max.

## Integration Points

`packed.rs` is private to `nvptx/mod.rs` but its public items are re-exported with `pub use packed::*`, making `f16x2` and its operations part of `core::arch::nvptx` under the unstable `stdarch_nvptx` feature.

The documentation maps each operation to PTX ISA half-precision packed instructions and CUDA C half2 intrinsics, making the API a Rust-facing counterpart to CUDA's `__hadd2`, `__hsub2`, `__hmul2`, `__fma2`, `__hmin2`, `__hmin2_nan`, `__hmax2`, and `__hmax2_nan` families.

## Risks

- The file notes that `#[assert_instr]` tests are not actually run on NVPTX because the target is `no_std` and cannot run the usual test harness. Instruction coverage is therefore weaker than the annotations suggest.
- NaN behavior differs between `f16x2_min`/`max` and `f16x2_min_nan`/`max_nan`; using the wrong API changes floating-point edge-case semantics.
- The type and functions are unstable under `stdarch_nvptx`.
- Correctness depends on LLVM's support for `v2f16` operations and the NVPTX backend's instruction selection.
- Because `f16x2` is a packed PTX type, ABI or layout assumptions must match the backend's representation.

## Test and Build Signals

- `cfg_attr(test, assert_instr(...))` annotations document expected PTX instruction forms for add, sub, mul, fma, neg, min, and max.
- Build success for `nvptx64` is the practical baseline signal that the `f16x2` type and LLVM intrinsic names are accepted.
- Stronger validation would use FileCheck-style codegen tests for the exact PTX instructions, as the file itself suggests.
- I did not run tests for this research pass.
