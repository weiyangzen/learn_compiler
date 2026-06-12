# Research: sources/rust/library/portable-simd/crates/core_simd/src/to_bytes.rs

## Purpose
This file defines byte-conversion APIs for SIMD vectors, analogous to scalar integer byte-order conversion methods.

## Important APIs/Data Structures
`ToBytes` is a sealed trait implemented for supported `Simd<T, N>` shapes. It defines associated type `Bytes`, a `Simd<u8, M>` with the same total byte width, and methods for native, big-endian, and little-endian conversion in both directions.

## Control Flow
`to_ne_bytes` and `from_ne_bytes` transmute between the original vector and its byte vector. Endian-specific methods conditionally swap element bytes before or after native conversion based on `target_endian`. The `swap_bytes!` macro handles floats by swapping their integer bit representations and integers by calling `swap_bytes`.

## Dependencies
It depends on `Simd`, `SimdElement`, `SimdFloat`, `SimdInt`, `SimdUint`, transmute support, and target pointer width cfgs for `usize`/`isize` implementations.

## Integration Points
`ToBytes` is re-exported from `simd` and the prelude. It integrates numeric vector APIs, bit reinterpretation for floats, and byte-vector operations.

## Risks
Implementations are generated only for lane counts where total bytes do not exceed the supported vector alias sizes. `f16` is not included here, while `f32` and `f64` are. Pointer-sized integer byte widths depend on target pointer width.

## Test/Build Signals
Tests should cover native, big-endian, and little-endian roundtrips for integers, floats, and pointer-sized integers on 32-bit and 64-bit targets, including big-endian CI targets where possible.
