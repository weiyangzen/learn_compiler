# Research: sources/rust/library/stdarch/crates/core_arch/src/arm_shared/mod.rs

## Purpose

This module contains APIs shared between 32-bit ARM and AArch64-family architecture modules. It centralizes ACLE barrier and hint intrinsics, conditionally exposes shared NEON support, and defines sealed traits used to constrain barrier arguments.

## Important APIs/Data Structures

- Public re-exports: `barrier::*`, `hints::*`, and conditionally `neon::*`.
- Conditional modules: `barrier`, `hints`, `neon`, and test-only `test_support`.
- The `sealed` module defines traits `Dmb`, `Dsb`, and `Isb`; barrier marker types implement these traits privately so users cannot pass arbitrary barrier arguments.
- The module-level `cfg_attr` allows `aarch64_softfloat_neon` warnings for AArch64 soft-float configurations, acknowledging that sound intrinsic use still requires enabling target features.

## Control Flow

There is no runtime flow. The file configures compile-time module exposure based on architecture and target features. `barrier` and `hints` are always included for the shared ARM layer. `neon` and `test_support` are included for AArch64, Arm64EC, ARMv7, or documentation builds.

## Dependencies

The module depends on child modules `barrier.rs`, `hints.rs`, and optionally `neon`. It also depends on Rust target `cfg` values such as `target_arch`, `target_abi`, and `target_feature`. The extensive developer notes summarize representative ARM targets and LLVM feature relationships used by downstream gating.

## Integration Points

`arm/mod.rs` re-exports this module for 32-bit ARM, and AArch64 modules also rely on the shared implementation. Barrier child modules depend on `sealed::{Dmb,Dsb,Isb}` from this file, so this module enforces the typed barrier argument model across architectures.

## Risks

- Incorrect target-feature assumptions in this central module can affect both ARM and AArch64 API exposure.
- NEON re-export stability differs between non-ARM targets and 32-bit ARM, so attribute changes need care.
- The sealed trait boundary is important for preventing invalid barrier immediates; making those traits public would weaken API safety.

## Test/Build Signals

Build matrices across ARMv4/v5/v6/v7, M-class, R-class, AArch64, and Arm64EC are the main signals. Test-only `test_support` is compiled for targets with NEON exposure, and child modules provide more specific instruction or behavior tests.
