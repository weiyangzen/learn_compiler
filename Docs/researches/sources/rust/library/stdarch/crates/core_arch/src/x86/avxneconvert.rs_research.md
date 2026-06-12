# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/avxneconvert.rs

## Purpose

This file implements AVX-NE-CONVERT x86 intrinsics for narrow floating-point conversion and broadcast operations. It covers BF16 and IEEE f16 inputs, converting selected even or odd 16-bit elements to `f32`, broadcasting scalar memory values to packed `f32`, and converting packed `f32` values back to BF16 packed vectors.

The file is a direct wrapper around LLVM x86 intrinsics. Some APIs are stable under `stdarch_x86_avx512` or `stdarch_x86_avx512fp16`, while scalar broadcast APIs are unstable under the BF16 or F16 feature tracking issues.

## Important APIs and Data Structures

The public APIs are scalar broadcast functions `_mm_bcstnebf16_ps`, `_mm256_bcstnebf16_ps`, `_mm_bcstnesh_ps`, and `_mm256_bcstnesh_ps`; even-index conversion functions `_mm_cvtneebf16_ps`, `_mm256_cvtneebf16_ps`, `_mm_cvtneeph_ps`, and `_mm256_cvtneeph_ps`; odd-index conversion functions `_mm_cvtneobf16_ps`, `_mm256_cvtneobf16_ps`, `_mm_cvtneoph_ps`, and `_mm256_cvtneoph_ps`; and packed `f32` to BF16 functions `_mm_cvtneps_avx_pbh` and `_mm256_cvtneps_avx_pbh`.

Important data structures include scalar `bf16` and `f16`, floating vector wrappers `__m128` and `__m256`, and half/bfloat vector wrappers `__m128bh`, `__m256bh`, `__m128h`, and `__m256h`. Several APIs take raw pointers to memory-backed vector values, matching the corresponding Intel memory-source intrinsic forms.

## Control Flow

Most wrappers are one-call functions. Pointer-based broadcast and conversion APIs pass the raw pointer directly to a linked LLVM intrinsic. Conversion functions returning `__m128` or `__m256` sometimes transmute the LLVM return value to the public wrapper type. The packed `f32` to BF16 functions pass the input vector directly to `vcvtneps2bf16_*` LLVM intrinsics.

All public functions are annotated with `#[target_feature(enable = "avxneconvert")]`. There is no runtime dispatch and no software fallback. Safety is pushed to callers for pointer-taking functions, which are `pub unsafe fn`.

## Dependencies

The file imports `crate::core_arch::x86::*`, relying on the x86 module for vector wrappers, scalar half/bfloat types, and `transmute`. It uses `stdarch_test::assert_instr` only under tests.

The `unsafe extern "C"` block declares LLVM link names for `vbcstnebf162ps`, `vbcstnesh2ps`, `vcvtneebf162ps`, `vcvtneeph2ps`, `vcvtneobf162ps`, `vcvtneoph2ps`, and `vcvtneps2bf16` in 128-bit and 256-bit forms. Tests additionally use `u16x4`, `u16x8`, `transmute_copy`, and `std::ptr::addr_of`.

## Integration Points

This module is part of the x86 stdarch intrinsic surface and tracks Intel Intrinsics Guide names for AVX-NE-CONVERT. It also intersects with the Rust half-precision and bfloat16 type surfaces, using `f16` and `bf16` values as scalar memory operands.

The wrapper's correctness depends on LLVM providing the exact conversion instructions and ABI signatures for pointer-source intrinsics. The test harness integration checks instruction mnemonics such as `vbcstnebf162ps`, `vbcstnesh2ps`, `vcvtneebf162ps`, `vcvtneeph2ps`, `vcvtneobf162ps`, `vcvtneoph2ps`, and `vcvtneps2bf16`.

## Risks

Pointer safety is the main risk. Many APIs take raw pointers to scalar or packed half/bfloat values; callers must pass valid pointers to properly initialized data. The functions do not check alignment, lifetime, or nullness before forwarding the pointer to LLVM.

Element selection is another risk. Even-index and odd-index conversions differ only by one mnemonic and wrapper name, so an incorrect LLVM link or test expectation would swap half of the data. BF16 and F16 conversion families also have similar names but different rounding and representation rules.

Stability is mixed across the file. Broadcast APIs remain unstable in this snapshot, while other conversion APIs are stable. Changes must preserve feature gates and issue numbers to avoid exposing unfinished APIs.

## Test and Build Signals

The test module defines BF16 bit patterns for one through eight and uses `f16` literals for half precision. Tests cover scalar broadcasts, even and odd BF16/F16 conversions for 128-bit and 256-bit inputs, and `f32` to BF16 conversions. Expected values are checked with vector equality helpers or by transmuting BF16 output vectors into integer lane vectors.

All tests use `#[simd_test(enable = "avxneconvert")]`, and wrappers include `assert_instr` attributes for the corresponding conversion instruction. No project build was run for this report; findings are from direct inspection of the listed source file only.
