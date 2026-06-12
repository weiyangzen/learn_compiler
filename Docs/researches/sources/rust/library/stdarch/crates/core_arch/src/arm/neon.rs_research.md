# Research: sources/rust/library/stdarch/crates/core_arch/src/arm/neon.rs

## Purpose

This file adds 32-bit ARM-specific NEON polynomial shift-insert intrinsics that are not directly provided by the shared NEON module. It wraps LLVM vector shift-insert operations while handling ARM target feature requirements and endian-specific lane layout.

## Important APIs/Data Structures

- Imported shared NEON types and helpers from `crate::core_arch::arm_shared::neon::*`.
- LLVM externs `vbsl_s8_` and `vbslq_s8_` are declared for bit select operations, though this file section primarily defines shift-insert wrappers.
- Public APIs include `vsli_n_p64`, `vsliq_n_p64`, `vsri_n_p64`, and `vsriq_n_p64`.
- Const generic `N` is validated with `static_assert!`: left insert uses `0 <= N <= 63`, right insert uses `1 <= N <= 64`.

## Control Flow

Each intrinsic converts polynomial vectors to integer vectors with `transmute`, calls `vshiftins_v1i64` or `vshiftins_v2i64` with a signed shift amount, and transmutes the result back. The `q` variants have separate little-endian and big-endian definitions; big-endian code applies `simd_shuffle!` before and after the operation to preserve lane semantics.

## Dependencies

The file depends on shared NEON vector aliases, `vshiftins_*` helpers, `transmute`, `simd_shuffle!`, and target features `neon,v7,aes`. Test builds use `stdarch_test::assert_instr` to assert `vsli.64` and `vsri.64` instruction selection.

## Integration Points

`arm_shared/mod.rs` exposes the shared NEON module for ARM targets, while this file is ARM-specific NEON glue in the `arm` module tree. The functions use ACLE intrinsic names and are unstable under `stdarch_arm_neon_intrinsics`, integrating with the same feature gate as other 32-bit ARM NEON APIs.

## Risks

- Endianness handling is subtle; the big-endian shuffle path must match ACLE lane numbering.
- Const generic bounds are part of safety and code generation correctness.
- The functions are unsafe and require `target_feature(enable = "neon,v7,aes")`; calling them without valid target support is invalid.

## Test/Build Signals

`cfg_attr(..., assert_instr(...))` verifies that the expected shift-insert instructions are emitted for ARM test builds. Compile-time static assertions validate immediate ranges.
