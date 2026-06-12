# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/sse41.rs

## Purpose
This file implements the x86 SSE4.1 intrinsic surface for 128-bit integer and floating-point vectors. It exposes stable `std::arch`-style functions for blend, extract/insert, min/max, widening conversion, dot product, rounding, multiply, SAD, packed test, and streaming-load operations, matching Intel intrinsic names and instruction behavior.

## Important APIs/Data Structures
- Public rounding constants include `_MM_FROUND_TO_NEAREST_INT`, `_MM_FROUND_TO_NEG_INF`, `_MM_FROUND_TO_POS_INF`, `_MM_FROUND_TO_ZERO`, `_MM_FROUND_CUR_DIRECTION`, `_MM_FROUND_NO_EXC`, and composed constants such as `_MM_FROUND_FLOOR`, `_MM_FROUND_CEIL`, `_MM_FROUND_TRUNC`, `_MM_FROUND_RINT`, and `_MM_FROUND_NEARBYINT`.
- Vector APIs are centered on `__m128i`, `__m128`, and `__m128d`; internal lane views use `i8x16`, `i16x8`, `i32x4`, `i64x2`, `u16x8`, `u32x4`, `f32x4`, and `f64x2`.
- Immediate-operand intrinsics are const-generic, for example `_mm_blend_epi16<const IMM8>`, `_mm_blend_pd<const IMM2>`, `_mm_blend_ps<const IMM4>`, `_mm_extract_ps<const IMM8>`, `_mm_insert_ps<const IMM8>`, `_mm_round_*<const ROUNDING>`, and `_mm_mpsadbw_epu8<const IMM8>`.
- LLVM-backed externs cover instructions that are not modeled directly with portable SIMD helpers, including selected insert, dot-product, rounding scalar, minpos, mpsadbw, testnzc, and stream-load behavior.

## Control Flow
Most functions are single-expression wrappers guarded by `#[target_feature(enable = "sse4.1")]`. Pure lane operations use `simd_select`, `simd_shuffle!`, `simd_extract!`, `simd_insert!`, casts, and transmutes to implement the exact packed semantics. Intrinsics requiring hardware-specific lowering call `unsafe extern "C"` LLVM intrinsics after validating const-generic immediates with `static_assert_uimm_bits!`.

The control flow is intentionally flat: validate immediates, reinterpret the vector into the needed lane type, perform the lane operation or call the LLVM intrinsic, and return the reassembled vector/scalar.

## Dependencies
- Imports `crate::core_arch::{simd::*, x86::*}` for SIMD vector aliases and x86 public types/helpers.
- Imports `crate::intrinsics::simd::*` for compiler SIMD operations and macros.
- Test builds import `stdarch_test::assert_instr`.
- Depends on local test helpers such as `assert_eq_m128i`, `assert_eq_m128`, and `assert_eq_m128d` from the x86 test module through `crate::core_arch::x86::*`.

## Integration Points
This module is part of the x86 architecture intrinsic namespace and is re-exported through the surrounding `core_arch` x86 module. Consumers call these functions only when SSE4.1 is statically enabled or after runtime feature detection and a target-feature wrapper. Tests integrate with the stdarch SIMD test harness using `#[simd_test(enable = "sse4.1")]` and `assert_instr` opcode checks.

## Risks
- Immediate constraints are central; an incorrect bit width would silently map to the wrong hardware instruction mode.
- Several implementations rely on lane casts and `transmute`, so lane ordering and signedness must exactly match Intel semantics.
- Floating-point rounding and scalar lane-preservation intrinsics are sensitive to exception suppression, MXCSR rounding mode, and upper-lane retention.
- LLVM instruction selection can differ by version; the file already documents one blend-domain assertion adjustment for LLVM behavior.
- Unsafe streaming load requires pointer validity and the hardware alignment/semantic requirements of the underlying instruction.

## Test/Build Signals
The in-file test module exercises each intrinsic family under `#[simd_test(enable = "sse4.1")]`, including const tests where the implementation is const-stable behind `stdarch_const_x86`. `assert_instr` annotations check generated mnemonics such as `pblendvb`, `pblendw`, `extractps`, `insertps`, `pmovs*`, `dpps`, `round*`, `ptest`, and `movntdqa`. A useful build signal is successful compilation of const-generic immediate calls plus passing opcode assertions on SSE4.1-capable test hosts.
