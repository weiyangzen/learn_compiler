# Research: sources/rust/library/compiler-builtins/libm/src/math/arch/aarch64/sqrt.rs

## Purpose

Provides aarch64 hardware square-root operations.

## Important APIs/Data Structures

`sqrtf16`, `sqrtf`, and `sqrt` use `fsqrt` inline assembly for half, single, and double precision.

## Control Flow

Each function executes `fsqrt` in place and returns the resulting register.

## Dependencies

Depends on `core::arch::asm`; half precision is cfg-gated on `f16_enabled` and `fp16`.

## Integration Points

Selected through the aarch64 arch module for public sqrt functions and internal callers such as hypot.

## Risks

Instruction suffix/register width mismatches would produce wrong code or assembly failures; cfg must prevent fp16 use without hardware support.

## Test/Build Signals

Target-specific build plus sqrt special-case tests for negative, zero, infinity, and NaN are the relevant signals.
