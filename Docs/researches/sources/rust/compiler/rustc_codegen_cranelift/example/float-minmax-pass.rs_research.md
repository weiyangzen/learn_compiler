# Research: sources/rust/compiler/rustc_codegen_cranelift/example/float-minmax-pass.rs

## Purpose

This run-pass example validates lowering of SIMD floating-point min/max intrinsics with NaN behavior.

## Important APIs/Data Structures

Important items are `#[repr(simd)] struct f32x4`, `f32x4::into_array`, and calls to `std::intrinsics::simd::{simd_minimum_number_nsz, simd_maximum_number_nsz}`.

## Control Flow

`main` constructs two vectors and a NaN vector, calls min/max intrinsics in both operand orders, and checks ordinary and NaN cases against expected arrays.

## Dependencies

Dependencies include nightly `repr_simd` and `core_intrinsics`, `std::mem::transmute`, target-specific NaN handling for MIPS, and SIMD intrinsic support.

## Integration Points

It is part of `BASE_SYSROOT_SUITE` as `aot.float-minmax-pass`, covering Cranelift SIMD codegen for scalar lane comparisons and NaN handling.

## Risks

Risks include incorrect intrinsic mapping, vector ABI/layout mismatches, target-specific NaN semantics, and unsupported SIMD features on some architectures.

## Test/Build Signals

Signals are successful AOT compile/run and all vector equality assertions passing.
