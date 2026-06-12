# Research: sources/rust/library/portable-simd/crates/core_simd/src/swizzle_dyn.rs

## Purpose
This file implements runtime-index byte swizzling for `Simd<u8, N>`, using architecture-specific intrinsics when available and a portable fallback otherwise.

## Important APIs/Data Structures
The public API is `Simd<u8, N>::swizzle_dyn(self, idxs) -> Self`. Helper functions include ARMv7 NEON `armv7_neon_swizzle_u8x16`, x86 AVX2 `avx2_pshufb`, unsafe generic `transize`, and x86 `zeroing_idxs`.

## Control Flow
`swizzle_dyn` matches on lane count and target features. It dispatches to NEON, SSSE3, wasm SIMD, AVX2, or AVX-512 intrinsics where supported. Unsupported sizes or targets use a scalar fallback that fills output lanes with `self[idx]` for in-range indices and zero for out-of-range indices.

## Dependencies
It depends on `Simd`, `core::mem`, target architecture modules under `core::arch`, target-feature cfgs, and comparison/selection traits for some x86 helpers.

## Integration Points
Dynamic byte swizzling complements const `simd_swizzle!` by supporting runtime index vectors. It is a low-level building block for byte permutation workloads and potentially vendor-optimized code paths.

## Risks
Target-feature dispatch is compile-time selected, so build-std or target-feature settings affect performance. `transize` relies on actual size agreement between Rust vector types and architecture intrinsic types. AVX2 ordering comments indicate performance sensitivity. Out-of-bounds indices must consistently produce zero across all backends.

## Test/Build Signals
Tests should compare intrinsic and fallback semantics for in-range and out-of-range indices at N = 8, 16, 32, and 64 where supported. CI target-feature matrices for x86, wasm, and ARM/NEON are important.
