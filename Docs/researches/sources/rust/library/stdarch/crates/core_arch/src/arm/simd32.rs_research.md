# Research: sources/rust/library/stdarch/crates/core_arch/src/arm/simd32.rs

## Purpose

This file implements ARM 32-bit SIMD/DSP intrinsics from ACLE section 8.5. It models packed byte and halfword vectors as 32-bit integer aliases and wraps LLVM ARM DSP intrinsics for parallel arithmetic, selection, multiply-add/subtract, and sum-of-absolute-differences operations.

## Important APIs/Data Structures

- Type aliases: `int8x4_t = i32`, `uint8x4_t = u32`, `int16x2_t = i32`, and `uint16x2_t = u32`.
- `dsp_call!` transmutes packed wrapper types into raw `i32` operands, calls an LLVM intrinsic wrapper, then transmutes the result back.
- Public wrappers include saturating add/subtract (`__qadd8`, `__qsub8`, `__qadd16`, `__qsub16`, `__qasx`, `__qsax`), signed arithmetic (`__sadd8`, `__sadd16`, `__sasx`, `__ssub8`), halving operations (`__shadd8`, `__shadd16`, `__shsub8`, `__shsub16`), unsigned subtraction (`__usub8`), GE-bit selection (`__sel`), multiply operations (`__smlad`, `__smlsd`, `__smuad`, `__smuadx`, `__smusd`, `__smusdx`), and SAD operations (`__usad8`, `__usada8`).
- The extern block links to LLVM names such as `llvm.arm.qadd8`, `llvm.arm.sadd16`, `llvm.arm.smlad`, and `llvm.arm.usad8`.

## Control Flow

Most wrappers forward directly to LLVM through `dsp_call!` or explicit `transmute` calls. `__usada8` composes locally by returning `__usad8(a, b) + c`. The test module constructs small SIMD vectors, transmutes them into packed aliases, calls wrappers, and compares with expected lane-wise results.

## Dependencies

The file depends on `crate::mem::transmute`, LLVM ARM intrinsics, `stdarch_test::assert_instr`, and test-only SIMD vector types from `crate::core_arch::simd`. Its availability is controlled by `arm/mod.rs` target-feature gates for v7-A/v7-R and v7E-M-like configurations.

## Integration Points

Public names match ACLE intrinsic spelling and are re-exported from `core::arch::arm` under `stdarch_arm_dsp`. These wrappers share DSP feature gating with `arm/dsp.rs` but cover packed SIMD32 operations rather than scalar halfword multiply instructions.

## Risks

- Packed vector aliases are plain integers, so correct lane interpretation depends entirely on transmute layout and target endianness expectations.
- Some docs appear to describe repeated `a - a` terms where the implementation uses both operands through LLVM; documentation should be checked before user-facing stabilization.
- GE and Q flag side effects are hard to validate from Rust tests even when return values match.
- `__usada8` uses Rust `+` on `u32`, so debug overflow behavior may differ from a wrapping machine instruction if overflow is possible.

## Test/Build Signals

The local test module covers each exposed operation with representative packed values. `assert_instr` annotations verify expected ARM instruction selection for supported test targets.
