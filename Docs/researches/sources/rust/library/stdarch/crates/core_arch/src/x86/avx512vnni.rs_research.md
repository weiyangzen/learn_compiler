# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/avx512vnni.rs

## Purpose

This file implements the x86 `core_arch` intrinsic wrappers for AVX-512 VNNI, AVX VNNI, AVX-VNNI-INT8, and AVX-VNNI-INT16 dot-product instructions. The public surface mirrors Intel intrinsic names for 128-bit, 256-bit, and 512-bit integer vector dot products that accumulate into 32-bit lanes, with variants for signed, unsigned, mixed-signedness, and saturating accumulation.

The module is a thin translation layer from Rust `__m128i`, `__m256i`, and `__m512i` wrapper types into LLVM x86 VNNI intrinsics. It also supplies AVX-512 writemask and zeromask forms by computing the unmasked result and selecting lanes with Rust SIMD mask helpers.

## Important APIs and Data Structures

The important data structures are x86 vector wrappers and mask aliases from `crate::core_arch::x86::*`: `__m128i`, `__m256i`, `__m512i`, `__mmask8`, and `__mmask16`. Internal lane vectors from `crate::core_arch::simd::*` model the exact element types passed to LLVM, including `i32x16`, `i32x8`, `i32x4`, `i16x32`, `i16x16`, `i16x8`, `u16x16`, `u16x8`, `i8x64`, `i8x32`, `i8x16`, `u8x64`, `u8x32`, and `u8x16`.

The main AVX-512/AVX-VNNI API families are `_mm*_dpwssd_epi32`, `_mm*_dpwssds_epi32`, `_mm*_dpbusd_epi32`, and `_mm*_dpbusds_epi32`. These operate on 16-bit or 8-bit adjacent groups and add to 32-bit accumulator lanes; `s` suffixes perform signed saturation. The `_avx_` named forms, such as `_mm256_dpwssd_avx_epi32`, use `#[target_feature(enable = "avxvnni")]`, while the non-AVX names use `avx512vnni` and, for 128/256-bit forms, `avx512vl`.

The later API families cover AVX-VNNI-INT8 and AVX-VNNI-INT16: `_mm*_dpbssd_epi32`, `_mm*_dpbssds_epi32`, `_mm*_dpbsud_epi32`, `_mm*_dpbsuds_epi32`, `_mm*_dpbuud_epi32`, `_mm*_dpbuuds_epi32`, `_mm*_dpwsud_epi32`, `_mm*_dpwsuds_epi32`, `_mm*_dpwusd_epi32`, `_mm*_dpwusds_epi32`, `_mm*_dpwuud_epi32`, and `_mm*_dpwuuds_epi32`. These are stable under `stdarch_x86_avx512` in this source snapshot and assert expected instruction mnemonics under test.

## Control Flow

The file has flat wrapper control flow. Each base intrinsic reinterprets the Rust vector wrapper into the lane vector expected by the LLVM intrinsic, calls that intrinsic, and transmutes the result back to the public wrapper type. For example, a 512-bit signed word dot product converts `src` to `i32x16`, `a` and `b` to `i16x32`, calls `vpdpwssd`, and returns `__m512i`.

Masked AVX-512 forms are implemented as small two-step wrappers. They call the corresponding unmasked intrinsic, convert the result to the accumulator lane vector, and use `simd_select_bitmask` to choose either computed lanes or `src` lanes for writemask forms. Zeromask forms select computed lanes or a zero vector such as `i32x16::ZERO`, `i32x8::ZERO`, or `i32x4::ZERO`.

There is no runtime feature detection or fallback path in this module. The `#[target_feature]` annotations encode the required CPU features, and callers must meet those contracts.

## Dependencies

The file imports `crate::core_arch::{simd::*, x86::*}` for vector lane types, x86 wrapper types, and helper conversion methods such as `as_i32x16()` and `as_i16x32()`. It imports `crate::intrinsics::simd::*` for `simd_select_bitmask` and uses `transmute` through the prelude available in this module context.

The `unsafe extern "C"` block binds Rust wrappers to LLVM intrinsics, including `llvm.x86.avx512.vpdpwssd.*`, `llvm.x86.avx512.vpdpwssds.*`, `llvm.x86.avx512.vpdpbusd.*`, `llvm.x86.avx512.vpdpbusds.*`, `llvm.x86.avxvnniint8.vpdp*`, and `llvm.x86.avxvnniint16.vpdp*`. Test-only dependencies are `stdarch_test::assert_instr` and `stdarch_test::simd_test`.

## Integration Points

This module is part of the x86 `core_arch` intrinsic surface and is expected to be re-exported through `core::arch::x86` and `std::arch::x86`. Its naming, argument ordering, feature gates, and documentation links intentionally track Intel's Intrinsics Guide.

The file integrates with the broader stdarch test harness through `#[cfg_attr(test, assert_instr(...))]` on each wrapper and through in-file `#[simd_test]` functions. It also depends on LLVM's x86 backend to lower the linked intrinsics to the advertised VNNI instructions and to preserve saturating versus non-saturating behavior.

## Risks

The main risk is semantic drift between Rust wrapper types and the exact LLVM intrinsic signatures. Signedness matters: many functions differ only by whether `a` and `b` are treated as signed or unsigned bytes/words, and a mistaken lane cast would still type-check while changing results. Saturating variants are similarly easy to confuse with non-saturating forms.

Mask semantics are another risk. The module implements mask and maskz forms in Rust rather than by exposing separate LLVM masked intrinsics, so lane widths, mask widths, and zero vectors must match the destination vector exactly. For 128-bit functions using `__mmask8`, only the low bits relevant to the number of `i32` lanes are meaningful.

Feature-gate accuracy is important. Some 128/256-bit forms are available through AVX VNNI while others require AVX-512 VNNI plus AVX-512VL, and the INT8/INT16 families use different target features. Incorrect annotations could compile code for unsupported CPUs or hide available instructions.

## Test and Build Signals

The test module exercises all intrinsic families with simple all-ones vectors. Expected results are `src + 2` for word pair dot products and `src + 4` for byte quad dot products, with mask tests checking both full-mask and zero-mask behavior. Separate `#[simd_test]` feature sets cover `avx512vnni`, `avx512vnni,avx512vl`, `avxvnni`, `avxvnniint8`, and `avxvnniint16`.

Instruction assertions check mnemonics such as `vpdpwssd`, `vpdpwssds`, `vpdpbusd`, `vpdpbusds`, `vpdpbssd`, `vpdpbssds`, `vpdpbsud`, `vpdpbsuds`, `vpdpbuud`, `vpdpbuuds`, `vpdpwsud`, `vpdpwsuds`, `vpdpwusd`, `vpdpwusds`, `vpdpwuud`, and `vpdpwuuds`. No project build was run for this report; findings are from direct inspection of the listed source file only.
