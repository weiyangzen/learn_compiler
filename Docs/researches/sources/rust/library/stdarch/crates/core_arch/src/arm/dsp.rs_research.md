# Research: sources/rust/library/stdarch/crates/core_arch/src/arm/dsp.rs

## Purpose

This file implements ARM DSP and saturating arithmetic intrinsics from ACLE section 8.3. It provides Rust wrappers for 16-bit multiply, multiply-accumulate, and saturating add/subtract instructions that are available on selected ARM profiles.

## Important APIs/Data Structures

- The `unsafe extern "unadjusted"` block links wrappers to LLVM ARM intrinsics such as `llvm.arm.smulbb`, `llvm.arm.smulbt`, `llvm.arm.smulwb`, `llvm.arm.qadd`, `llvm.arm.qsub`, and `llvm.arm.smla*`.
- Public wrappers include `__smulbb`, `__smulbt`, `__smultb`, `__smultt`, `__smulwb`, `__smulwt`, `__qadd`, `__qsub`, `__qdbl`, `__smlabb`, `__smlabt`, `__smlatb`, `__smlatt`, `__smlawb`, and `__smlawt`.
- `#[cfg_attr(test, assert_instr(...))]` ties wrappers to expected instruction mnemonics in instruction-output tests.

## Control Flow

Each public function is a thin inline unsafe wrapper around a matching LLVM intrinsic. `__qdbl` is the only local composition: it doubles by calling `arm_qadd(a, a)`. The test module builds packed `i16x2` values, transmutes them to `i32`, invokes wrappers, and compares scalar expected results.

## Dependencies

The file depends on LLVM ARM intrinsics and, in tests, `stdarch_test::assert_instr`, `stdarch_test::simd_test`, `crate::core_arch::arm::*`, and SIMD helper types such as `i16x2`. The parent `arm/mod.rs` controls when this module is compiled and re-exported.

## Integration Points

`arm/mod.rs` conditionally includes and re-exports this module for ARM feature combinations matching ACLE DSP availability. The public names intentionally match ACLE intrinsic spellings, making this file part of the user-facing `core::arch::arm` API.

## Risks

- The wrappers are unsafe because callers must ensure the target supports the required instruction set.
- Several operations depend on ARM Q flag behavior; return values can be correct while flag side effects remain hard to test portably.
- Test helper functions near the bottom include some functions without `#[test]`, so not every example-like check is automatically executed.
- Documentation and implementation must keep lower/high halfword ordering consistent, especially around `smulbt` versus `smultb`.

## Test/Build Signals

Tests cover representative multiply, saturating add/subtract, and multiply-accumulate behavior using packed SIMD values. `assert_instr` checks expected instruction selection when compiling tests for suitable ARM targets.
