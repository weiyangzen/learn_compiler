# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/avx512vp2intersect.rs

## Purpose

This file implements the x86 `core_arch` wrappers for AVX-512 VP2INTERSECT instructions, which compare two packed integer vectors and return two mask registers describing which elements in each vector have matches in the other vector. The public functions mirror Intel's `_mm*_2intersect_epi32` and `_mm*_2intersect_epi64` intrinsics for 128-bit, 256-bit, and 512-bit vectors.

The API is marked unstable under `stdarch_x86_avx512vp2intersect` and issue `111137`, indicating this intrinsic family is not yet part of the stable Rust surface in this snapshot.

## Important APIs and Data Structures

The public APIs are `_mm_2intersect_epi32`, `_mm_2intersect_epi64`, `_mm256_2intersect_epi32`, `_mm256_2intersect_epi64`, `_mm512_2intersect_epi32`, and `_mm512_2intersect_epi64`. All are `pub unsafe fn` because they write through raw mask pointers supplied by the caller.

The vector inputs use `__m128i`, `__m256i`, or `__m512i`. The output masks use `*mut __mmask8` for 128/256-bit forms and for the 512-bit 64-bit-lane form, while the 512-bit 32-bit-lane form uses `*mut __mmask16` because it has 16 lanes. Internally, the code uses `i32x4`, `i32x8`, `i32x16`, `i64x2`, `i64x4`, and `i64x8` lane vectors through helper methods such as `as_i32x4()` and `as_i64x8()`.

## Control Flow

Each wrapper has the same structure: convert the two input vectors to the correct signed lane vector, call the corresponding LLVM VP2INTERSECT intrinsic, and assign the returned tuple into the two raw output pointers. There is no additional loop, fallback, or software emulation.

Feature requirements differ by width. The 128-bit and 256-bit forms require `avx512vp2intersect,avx512vl`; 512-bit forms require `avx512vp2intersect,avx512f`. The instruction assertion attributes expect either `vp2intersectd` for 32-bit lanes or `vp2intersectq` for 64-bit lanes.

## Dependencies

The file imports `crate::core_arch::{simd::*, x86::*}` for vector lane types and public x86 vector/mask aliases. It uses `stdarch_test::assert_instr` only when tests are compiled.

The `unsafe extern "C"` block declares six LLVM intrinsics: `llvm.x86.avx512.vp2intersect.d.128`, `.q.128`, `.d.256`, `.q.256`, `.d.512`, and `.q.512`. These return tuple masks such as `(u8, u8)` or `(u16, u16)` depending on lane count.

## Integration Points

This module integrates with the x86 stdarch surface as a direct Intel intrinsic mapping. Its output contract is pointer-based rather than returning a Rust tuple, matching the C intrinsic API shape where two mask registers are written through output parameters.

It also integrates with LLVM at an ABI-sensitive point: Rust must represent tuple mask returns from `extern "C"` LLVM intrinsics correctly. The file uses `#[allow(improper_ctypes)]` to permit those tuple-return declarations.

## Risks

The most direct safety risk is raw pointer output. Callers must pass valid, writable, correctly aligned pointers for `k1` and `k2`; null, dangling, aliased in invalid ways, or read-only pointers cause undefined behavior. The wrapper immediately writes `(*k1, *k2) = ...`, so there is no defensive validation.

Mask width correctness is also important. The 512-bit epi32 form writes `__mmask16`, but all other forms write `__mmask8`. Accidentally using the wrong output type would truncate high lanes or expose uninitialized bits. The use of signed lane vectors is a representation choice for equality comparison; changing lane widths would break mask bit ordering.

The feature is unstable, so downstream code should expect API or behavior adjustments before stabilization. CPU availability is narrow, making runtime test coverage dependent on hardware or emulator support.

## Test and Build Signals

The test module contains one `#[simd_test]` per public wrapper. Tests build vectors with overlapping ranges and duplicate cases, call the intrinsic, and assert expected `k1` and `k2` bit patterns. Feature gating distinguishes `avx512vp2intersect,avx512vl` for 128/256-bit tests and `avx512vp2intersect,avx512f` for 512-bit tests.

Instruction assertions expect `vp2intersectd` or `vp2intersectq`, providing a codegen signal in addition to behavioral mask checks. No project build was run for this report; findings are from direct inspection of the listed source file only.
