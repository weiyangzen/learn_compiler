# Research: sources/rust/library/stdarch/crates/core_arch/src/arm/mod.rs

## Purpose

This is the top-level 32-bit ARM architecture module. It selects and re-exports ARM-specific saturating, DSP, SIMD32, and shared ARM/NEON APIs according to target features and ACLE compatibility notes.

## Important APIs/Data Structures

- Conditional submodules: `sat`, `dsp`, and `simd32`.
- Re-exports: `pub use self::sat::*`, `pub use self::dsp::*`, `pub use self::simd32::*`, and `pub use crate::core_arch::arm_shared::*`.
- Feature gating encodes ACLE/LLVM differences for `v6`, `v5te`, `mclass`, and `dsp`.
- The module imports `stdarch_test::assert_instr` under tests for child modules that use instruction assertions.

## Control Flow

There is no runtime flow. The module's behavior is compile-time configuration: include saturating intrinsics for `v6` or docs, include DSP for `v5te` non-M-class or M-class DSP targets, include SIMD32 for v7-A/v7-R or v7E-M style targets, and always re-export shared ARM functionality under the NEON intrinsic unstable feature.

## Dependencies

This file depends on local modules `sat.rs`, `dsp.rs`, and `simd32.rs`, plus the shared `crate::core_arch::arm_shared` module. Its gating comments depend on ACLE section interpretations and LLVM target-feature behavior.

## Integration Points

Consumers use this module through `core::arch::arm`. It is the integration layer that decides which lower-level wrapper files are visible for each ARM target. It also bridges 32-bit ARM users to shared ARM/AArch64 barrier, hint, and NEON code through `arm_shared`.

## Risks

- Incorrect `cfg` expressions can expose intrinsics on unsupported targets or hide them on supported ones.
- LLVM's `+dsp` handling differs from ACLE's `__ARM_FEATURE_DSP`, and this module explicitly works around that by gating some DSP support on `+v5te`.
- Shared ARM re-exports mean changes in `arm_shared` can affect 32-bit ARM API shape even when this file is unchanged.

## Test/Build Signals

Builds across representative ARM targets are the main signal because the file is mostly feature gating. Child modules provide unit and instruction-selection tests once included by these `cfg` paths.
