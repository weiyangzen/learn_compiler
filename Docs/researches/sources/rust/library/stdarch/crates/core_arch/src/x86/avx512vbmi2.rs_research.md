# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/avx512vbmi2.rs

## Purpose

`avx512vbmi2.rs` exposes Rust `core_arch::x86` wrappers for Intel AVX-512 VBMI2 intrinsics. It covers byte and word expand/compress operations, unaligned expand loads, compress stores, and double-shift/funnel-shift operations over 16-, 32-, and 64-bit lanes. The file maps the public `_mm*` API surface onto LLVM x86 intrinsics or portable SIMD building blocks while preserving Intel intrinsic naming, mask semantics, target-feature gating, stability attributes, and instruction assertions.

## Important APIs and Data Structures

- Public vector types are `__m128i`, `__m256i`, and `__m512i`, with lane views such as `i8x16`, `i8x32`, `i8x64`, `i16x8`, `i16x16`, `i16x32`, `i32x4`, `i32x8`, `i32x16`, `i64x2`, `i64x4`, and `i64x8`.
- Mask types are `__mmask8`, `__mmask16`, `__mmask32`, and `__mmask64`; the selected width follows the number of lanes, not just the vector register size.
- Expand-load APIs include `_mm512_mask_expandloadu_epi16`, `_mm256_mask_expandloadu_epi16`, `_mm_mask_expandloadu_epi16`, and the matching `maskz` forms, plus equivalent `epi8` variants.
- Compress-store APIs include `_mm512_mask_compressstoreu_epi16`, `_mm256_mask_compressstoreu_epi16`, `_mm_mask_compressstoreu_epi16`, and equivalent `epi8` variants.
- Register compress/expand APIs include `_mm*_mask_compress_epi{8,16}`, `_mm*_maskz_compress_epi{8,16}`, `_mm*_mask_expand_epi{8,16}`, and `_mm*_maskz_expand_epi{8,16}`.
- Variable double-shift APIs include `_mm{,256,512}_shldv_epi{16,32,64}`, `_mm{,256,512}_shrdv_epi{16,32,64}`, and their mask/maskz variants.
- Immediate double-shift APIs include `_mm{,256,512}_shldi_epi{16,32,64}` and `_mm{,256,512}_shrdi_epi{16,32,64}`, again with mask/maskz variants and `const IMM8: i32` parameters.
- The extern block declares LLVM symbols for AVX-512 mask compress store, register compress, register expand, and expand-load intrinsics.

## Control Flow

The file is mostly a direct wrapper layer. Each public intrinsic chooses the correct lane view, calls the corresponding LLVM intrinsic or SIMD helper, and transmutes the result back to the Intel vector type.

Expand-load wrappers are `unsafe` because they dereference caller-provided memory. The `mask` variants pass the caller's source vector to the LLVM expand-load intrinsic so inactive lanes preserve `src`; the `maskz` variants call the `mask` form with a zero vector. Compress-store wrappers are also `unsafe`, cast the typed destination pointer when needed, and call the appropriate `vcompressstore*` LLVM intrinsic.

Register compress/expand wrappers are safe functions guarded by `#[target_feature]`. They call `vpcompress*` or `vpexpand*` with either the caller-provided passthrough vector or a zero vector for `maskz` behavior. The semantic distinction is that compress packs active lanes toward the low lane positions while expand scatters contiguous source lanes into active destination positions.

Variable double shifts use `simd_funnel_shl` and `simd_funnel_shr`. Before shifting, the per-lane count vector is masked with lane-width limits: `63` for 64-bit lanes, `31` for 32-bit lanes, and `15` for 16-bit lanes. Masked forms compute the unmasked shifted value, then use `simd_select_bitmask` to choose shifted lanes or passthrough lanes; `maskz` forms choose shifted lanes or the lane-width zero vector.

Immediate double shifts are thin const-generic adapters over the variable forms. They assert `IMM8` fits in 8 bits with `static_assert_uimm_bits!`, broadcast it into a vector with `_mm*_set1_epi*`, and then delegate to `shldv` or `shrdv`. Masked immediate forms repeat the same select pattern used by variable shifts.

## Dependencies

The module imports `crate::core_arch::{simd::*, x86::*}` and `crate::intrinsics::simd::*` for vector types, constructors, lane conversions, zero constants, transmute, funnel shifts, bitwise masking, and mask selection. Test-only code imports `stdarch_test::{assert_instr, simd_test}`, `crate::core_arch::assert_eq_const`, x86 test helpers, and `crate::hint::black_box`.

Compilation depends on Rust's `#[target_feature]` support for `avx512vbmi2` and `avx512vl`, LLVM's `llvm.x86.avx512.mask.*` intrinsic names, `#[stable(feature = "stdarch_x86_avx512", since = "1.89")]`, and const-intrinsic gates such as `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`.

## Integration Points

This file is part of the x86 `core_arch` intrinsic surface. Callers reach these APIs through Rust's architecture-specific intrinsic modules and must either compile with the required target features or call them from appropriately gated code.

The LLVM extern declarations are the backend integration point for operations that are not expressed through generic SIMD helpers, especially masked expand loads, compress stores, and byte/word register expand/compress. The `assert_instr` attributes connect the wrappers to codegen tests by requiring expected instructions such as `vpexpandw`, `vpexpandb`, `vpcompressw`, `vpcompressb`, `vpshldv*`, `vpshrdv*`, and immediate double-shift opcodes.

The embedded test module is the behavioral integration point for `stdarch_test`. Tests are feature-gated with `#[simd_test(enable = "...")]` so 512-bit variants require `avx512vbmi2`, while 128- and 256-bit variants also require `avx512vl`.

## Risks

Mask-width mismatches are the highest-risk maintenance area. Byte, word, dword, and qword operations use different mask widths for the same register size, and incorrect mask types would silently alter lane preservation or zeroing behavior.

Memory wrappers are unsafe and rely on callers to provide valid pointers with enough readable or writable elements for the active mask population. Expand loads consume contiguous memory only for active lanes, while compress stores write only active lanes compacted from low memory addresses; both patterns can be easy to misuse when the mask popcount is not tracked.

Double-shift wrappers depend on correct operand ordering. `shld` uses `simd_funnel_shl(a, b, count)`, while `shrd` uses `simd_funnel_shr(b, a, count)` to match Intel's documented concatenation order. Swapping operands would produce plausible but wrong results. Immediate forms delegate through variable forms, so a bug in the shared funnel-shift implementation affects both API families.

The file contains comments near some `shrdi` `assert_instr` attributes saying the expected instruction "should be" a different mnemonic. That makes codegen assertions a notable review point if instruction selection or test expectations are updated.

## Test and Build Signals

Strong build signals are successful compilation of this module with `avx512vbmi2` alone for 512-bit APIs and with `avx512vbmi2,avx512vl` for 128-/256-bit APIs, plus successful resolution of all `llvm.x86.avx512.mask.*` link names.

Behavioral tests cover register compress/expand for `epi8` and `epi16`, variable and immediate `shld`/`shrd` for 16-, 32-, and 64-bit lanes, masked passthrough behavior, maskz zeroing, expand-load memory ordering, and compress-store memory compaction. Many shift tests are `const fn`, which also signals const-evaluation compatibility for the const-unstable APIs.

Codegen signals come from `assert_instr` expectations on each public wrapper. Passing tests should show the intended AVX-512 instructions are emitted, while failing assertions point to either an implementation regression or an intentional backend instruction-selection change that needs synchronized test updates.
