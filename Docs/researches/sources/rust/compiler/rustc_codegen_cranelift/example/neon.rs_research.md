# Research: sources/rust/compiler/rustc_codegen_cranelift/example/neon.rs

## Purpose

`neon.rs` validates AArch64 NEON intrinsic lowering and portable SIMD interoperation, while compiling to a no-op on non-AArch64 targets.

## Important APIs/Data Structures

Important APIs are `std::arch::aarch64::*` intrinsics, portable SIMD vector types such as `i8x8`, `u16x4`, `f32x2`, `std::mem::transmute`, and many `test_vp*` functions for pairwise min, max, and add operations.

## Control Flow

On AArch64, `main` calls the unsafe NEON test functions, each constructing vectors, invoking an architecture intrinsic, transmuting results back to portable SIMD vectors, and asserting expected lane values. On other targets, cfg removes the body-specific coverage.

## Dependencies

Dependencies include AArch64 target support, optional nightly `portable_simd`, target intrinsics, SIMD layout compatibility, and the standard library.

## Integration Points

It is part of `BASE_SYSROOT_SUITE` as `aot.neon`, giving architecture-specific coverage when the target supports it.

## Risks

Risks include intrinsic availability drift, incorrect vector ABI or lane ordering, cfg coverage gaps on non-AArch64 hosts, and unsafe transmute layout assumptions.

## Test/Build Signals

Signals are successful AOT compile/run on AArch64 with all intrinsic assertions passing; on other architectures, successful compilation still confirms cfg hygiene but not NEON behavior.
