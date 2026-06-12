# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/avx512dq.rs

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_df6f2a2a4eb9_0001: lines 1-5437
- chunk_68f246feac92_0002: lines 5438-11159

## Synthesized Findings

### chunk_df6f2a2a4eb9_0001 lines 1-5437

# Chunk Research: chunk_df6f2a2a4eb9_0001

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512dq.rs`
Line range: 1-5437

## Scope

This chunk is the opening 5,437-line slice of Rust's `core_arch` AVX-512DQ x86 intrinsic wrapper module. It begins with imports from `crate::core_arch::{simd::*, x86::*}`, `crate::intrinsics::simd::*`, and `mem::transmute`, then defines public wrappers for AVX-512DQ and AVX-512DQ+VL intrinsics through the start of the single-precision `Range` family.

The visible code defines 329 public functions before the chunk boundary. Most wrappers are pure vector or mask transformations over `__m128`, `__m128d`, `__m128i`, `__m256`, `__m256d`, `__m256i`, `__m512`, `__m512d`, `__m512i`, `__mmask8`, and `__mmask16`. Five public functions are `const unsafe fn` because they dereference caller-provided pointers for mask test/load/store helpers. The chunk ends at line 5437 on the signature of `_mm_range_ps`; that function body and the rest of the range/fp-class/test module content are outside this requested range.

## APIs Defined

Major API families in this chunk:

- Bitwise floating-point logic: masked and zero-masked `and`, `andnot`, `or`, and `xor` variants for packed `pd` and `ps` lanes. Full 512-bit forms implement raw bit logic through integer SIMD vectors (`u64x8` or `u32x16`) and narrower masked forms often delegate to existing SSE/AVX helpers before applying AVX-512 masks.
- Broadcasts: `broadcast_f32x2`, `broadcast_f32x8`, `broadcast_f64x2`, `broadcast_i32x2`, `broadcast_i32x8`, `broadcast_i64x2`, with unmasked, writemask, and zeromask variants for the supported destination widths.
- Extract operations: lane-block extraction for `f32x8`, `f64x2`, `i32x8`, and `i64x2`, selected by `IMM8` and guarded by `static_assert_uimm_bits!`. Masked variants preserve `src` lanes or zero inactive lanes.
- Insert operations: lane-block insertion for the same float and integer block sizes. Implementations use casts plus `simd_shuffle!`, with `IMM8` selecting the destination block.
- Conversions: signed and unsigned 64-bit integer to floating-point conversions, floating-point to signed and unsigned 64-bit integer conversions, and truncating floating-point to integer conversions. These include 128-, 256-, and 512-bit forms where AVX-512VL is required for narrow vectors.
- 64-bit integer multiply: `_mm_mullo_epi64`, `_mm256_mullo_epi64`, `_mm512_mullo_epi64`, plus mask and maskz variants, implemented with `simd_mul`.
- Mask-register utilities: conversion between `__mmask8` and `u32`, 8-bit and 16-bit mask addition/logical/test helpers, 8-bit mask shifts, raw load/store helpers, vector-to-mask sign extraction helpers, and mask-to-vector expansion helpers.
- Range operations: visible definitions cover `_mm512_range_round_pd`, `_mm512_mask_range_round_pd`, `_mm512_maskz_range_round_pd`, non-SAE `pd` forms for 128/256/512-bit vectors, and the 512-bit `ps` SAE forms. The final visible item is only the signature of `_mm_range_ps`.

API attributes are part of the public contract:

- `#[target_feature(enable = "avx512dq")]` appears on full-width AVX-512DQ operations.
- `#[target_feature(enable = "avx512dq,avx512vl")]` appears on 128-bit and 256-bit VL forms.
- `#[stable(feature = "stdarch_x86_avx512", since = "1.89")]` marks these wrappers as stable public intrinsics.
- Many `const fn` wrappers carry `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`.
- Immediate and rounding parameters use const generics plus `#[rustc_legacy_const_generics(...)]` for legacy intrinsic call syntax.

## Control Flow

Most functions follow a small wrapper pattern rather than complex branching:

- Unmasked forms compute the operation directly, often through a lower-level architecture intrinsic such as `vcvtqq2pd_512`, `vcvttpd2qq_512`, `vrangepd_512`, or through portable SIMD intrinsics such as `simd_and`, `simd_or`, `simd_xor`, `simd_mul`, and `simd_shuffle!`.
- Masked forms either call the unmasked operation and merge with `src` using `simd_select_bitmask(k, computed, src_lanes)`, or call a backend intrinsic that accepts `src` and `k` directly.
- Maskz forms either call the masked form with a zero vector source or call `simd_select_bitmask` with a `ZERO` vector.
- Non-rounding conversion wrappers generally use `_MM_FROUND_CUR_DIRECTION`; `_round` and `_round...` variants validate `ROUNDING` or `SAE` const parameters and pass them to the backend intrinsic.
- Extract and insert operations branch on `IMM8 & mask` inside `match` expressions after compile-time range checks. The branch is const-generic controlled, so valid codegen should fold it for constant immediates.
- Range wrappers validate `IMM8` as a 4-bit immediate. The SAE variants additionally validate `SAE`, then delegate to mask forms or call `vrangepd_*` / `vrangeps_512`.

There is no module-level initialization, no loops, and no persistent control state in this chunk. Control flow is dominated by wrapper delegation and immediate-argument validation macros.

## State And Data Effects

The module has no global mutable state. Most APIs are pure with respect to Rust memory: they consume vector/mask values and return vector/mask values. Observable effects are limited to:

- Floating-point conversion and range instructions may depend on MXCSR rounding mode when `_MM_FROUND_CUR_DIRECTION` is used. SAE-controlled variants may suppress exceptions according to the `SAE` immediate.
- Masked wrappers preserve inactive lanes from `src`; maskz wrappers replace inactive lanes with zero. Correct lane count matters: `__mmask16` is used for 16 packed 32-bit lanes, while many 64-bit-lane operations use `__mmask8`.
- `_kortest_mask8_u8`, `_ktest_mask16_u8`, and `_ktest_mask8_u8` write a result byte through an output pointer supplied by the caller.
- `_load_mask8` reads through a raw `*const __mmask8`; `_store_mask8` writes through a raw `*mut __mmask8`.
- Unmasked conversion wrappers that use undefined source vectors, such as some conversion helpers delegating to masked forms with all mask bits set, rely on every relevant result lane being overwritten.

The unsafe blocks are primarily representation casts between Rust SIMD/vector wrapper types and backend vector types. The caller-facing unsafety is only on raw-pointer helpers in this chunk.

## Dependencies

Internal dependencies visible in this chunk:

- Type definitions and many helper intrinsics from `crate::core_arch::x86::*`, including `__m*` vector types, `__mmask*` mask types, zero/undefined/set helpers, comparison helpers, movement helpers, and rounding constants such as `_MM_FROUND_CUR_DIRECTION`.
- Portable SIMD vector aliases and lane conversions from `crate::core_arch::simd::*`, such as `f32x4`, `f32x8`, `f32x16`, `f64x2`, `f64x4`, `f64x8`, `i32x8`, `i32x16`, `i64x2`, `i64x4`, `i64x8`, `u32x16`, `u64x8`, and their `ZERO` constants.
- Compiler SIMD intrinsics from `crate::intrinsics::simd::*`, including `simd_and`, `simd_or`, `simd_xor`, `simd_mul`, `simd_select_bitmask`, and `simd_shuffle!`.
- Architecture backend intrinsics with names such as `vcvtqq2pd_*`, `vcvtuqq2pd_*`, `vcvtpd2qq_*`, `vcvttpd2qq_*`, `vcvttps2uqq_*`, `vrangepd_*`, and `vrangeps_512`.
- Assertion macros such as `static_assert_uimm_bits!`, `static_assert_rounding!`, and `static_assert_sae!`, which enforce valid const-generic immediate domains.
- Test-only `assert_instr` attributes encode expected instruction mnemonics and immediate examples, but the test module itself starts after this chunk.

The file depends on neighboring x86 modules for the non-DQ helpers it calls, for example `_mm_and_pd`, `_mm256_and_ps`, `_mm_setzero_*`, `_mm512_set1_epi64`, `_mm*_maskz_mov_epi*`, and `_mm*_cmplt_epi*`.

## Risks And Invariants

- Target-feature annotations must match the instruction width. Accidentally dropping `avx512vl` from 128/256-bit forms, or adding it incorrectly to 512-bit-only forms, changes runtime feature requirements and codegen availability.
- Mask type and lane count must match the operation. A `__mmask8` is correct for up to eight 64-bit lanes and for several narrow return vectors; `__mmask16` is required for 16 packed 32-bit lanes. Using the wrong mask width can silently preserve or zero the wrong lanes.
- `simd_select_bitmask` operand order is semantically important: selected/computed lanes must be first and fallback `src` or zero lanes second. Reversing them would invert mask semantics.
- Immediate validation is part of sound API behavior and expected LLVM lowering. Extract/insert immediates are usually 1- or 2-bit values; range immediates are 4-bit values; rounding/SAE immediates have separate validation macros.
- Conversion wrappers that use undefined vectors as masked sources are only correct when the active mask covers all lanes that become observable. A future change to those masks could expose undefined lane contents.
- `transmute` casts assume identical vector sizes and layouts between Rust wrapper types and SIMD lane types. Any type-shape change in shared x86 SIMD definitions would need coordinated updates.
- Pointer helpers are unsafe for alignment, validity, aliasing, and lifetime reasons. They are intentionally thin wrappers over loads/stores and do not check null or provenance.
- The chunk boundary is mid-item at `_mm_range_ps`; treating lines 1-5437 as a standalone Rust unit would be syntactically incomplete because the function body begins on line 5438.

## Unresolved Cross-Chunk References

- `_mm_range_ps` is only introduced at line 5437; its body and the rest of the single-precision range wrappers are in the next chunk.
- Later parts of `avx512dq.rs` contain additional AVX-512DQ intrinsic families, including the remainder of `Range`, `Reduce`, `FP-Class`, and the `mod tests` module starting after line 7383.
- The backend intrinsic definitions/lowering for `vcvt*`, `vrange*`, and mask-register operations are outside this file slice, so exact LLVM intrinsic signatures and instruction selection are external.
- Helper intrinsics imported from other x86 modules, especially SSE/AVX base operations and mask movement/comparison helpers, are not defined in this chunk.
- The compile-test expectations attached through `#[cfg_attr(test, assert_instr(...))]` are visible, but the runtime and codegen tests validating these wrappers are outside the requested range.


### chunk_68f246feac92_0002 lines 5438-11159

# Chunk Research: chunk_68f246feac92_0002

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512dq.rs`
Line range: 5438-11159

## Scope

This chunk is the tail half of the AVX-512DQ x86 intrinsic wrapper module. It begins inside the body of `_mm_range_ps` whose signature is just before the requested range, then defines the remaining range wrappers, all reduce wrappers, all fpclass wrappers, the `unsafe extern "C"` declarations for LLVM x86 AVX-512DQ intrinsics, and the complete `#[cfg(test)] mod tests` body through the file end.

The production APIs in this chunk are stable Rust stdarch intrinsics for AVX-512DQ and, for 128/256-bit vector forms, AVX-512VL. They expose Intel-style names, validate immediate operands with compile-time assertions, translate Rust SIMD wrapper types into lane vector types, call LLVM intrinsics, and translate results back.

## APIs

Visible public wrapper groups:

- Range single-precision packed wrappers: `_mm_mask_range_ps`, `_mm_maskz_range_ps`, `_mm256_range_ps`, `_mm256_mask_range_ps`, `_mm256_maskz_range_ps`, `_mm512_range_ps`, `_mm512_mask_range_ps`, `_mm512_maskz_range_ps`. The unmasked `_mm_range_ps` body is visible, but its signature and docs begin at line 5437 just outside this chunk.
- Range scalar double wrappers: `_mm_range_round_sd`, `_mm_mask_range_round_sd`, `_mm_maskz_range_round_sd`, `_mm_mask_range_sd`, `_mm_maskz_range_sd`.
- Range scalar single wrappers: `_mm_range_round_ss`, `_mm_mask_range_round_ss`, `_mm_maskz_range_round_ss`, `_mm_mask_range_ss`, `_mm_maskz_range_ss`.
- Reduce packed double wrappers: `_mm512_reduce_round_pd`, `_mm512_mask_reduce_round_pd`, `_mm512_maskz_reduce_round_pd`, `_mm_reduce_pd`, `_mm_mask_reduce_pd`, `_mm_maskz_reduce_pd`, `_mm256_reduce_pd`, `_mm256_mask_reduce_pd`, `_mm256_maskz_reduce_pd`, `_mm512_reduce_pd`, `_mm512_mask_reduce_pd`, `_mm512_maskz_reduce_pd`.
- Reduce packed single wrappers: `_mm512_reduce_round_ps`, `_mm512_mask_reduce_round_ps`, `_mm512_maskz_reduce_round_ps`, `_mm_reduce_ps`, `_mm_mask_reduce_ps`, `_mm_maskz_reduce_ps`, `_mm256_reduce_ps`, `_mm256_mask_reduce_ps`, `_mm256_maskz_reduce_ps`, `_mm512_reduce_ps`, `_mm512_mask_reduce_ps`, `_mm512_maskz_reduce_ps`.
- Reduce scalar double wrappers: `_mm_reduce_round_sd`, `_mm_mask_reduce_round_sd`, `_mm_maskz_reduce_round_sd`, `_mm_reduce_sd`, `_mm_mask_reduce_sd`, `_mm_maskz_reduce_sd`.
- Reduce scalar single wrappers: `_mm_reduce_round_ss`, `_mm_mask_reduce_round_ss`, `_mm_maskz_reduce_round_ss`, `_mm_reduce_ss`, `_mm_mask_reduce_ss`, `_mm_maskz_reduce_ss`.
- FP-class mask wrappers: packed double `_mm_fpclass_pd_mask`, `_mm_mask_fpclass_pd_mask`, `_mm256_fpclass_pd_mask`, `_mm256_mask_fpclass_pd_mask`, `_mm512_fpclass_pd_mask`, `_mm512_mask_fpclass_pd_mask`; packed single `_mm_fpclass_ps_mask`, `_mm_mask_fpclass_ps_mask`, `_mm256_fpclass_ps_mask`, `_mm256_mask_fpclass_ps_mask`, `_mm512_fpclass_ps_mask`, `_mm512_mask_fpclass_ps_mask`; scalar `_mm_fpclass_sd_mask`, `_mm_mask_fpclass_sd_mask`, `_mm_fpclass_ss_mask`, `_mm_mask_fpclass_ss_mask`.

The `unsafe extern "C"` block declares LLVM intrinsic bindings for conversion families defined earlier in the file, plus the range/reduce/fpclass wrappers visible here:

- `vcvt*`, `vcvtt*`, and unsigned `vcvtu*`/`vcvttu*` conversion bindings for 128/256/512-bit forms.
- `vrangepd_*`, `vrangeps_*`, `vrangesd`, `vrangess`.
- `vreducepd_*`, `vreduceps_*`, `vreducesd`, `vreducess`.
- `vfpclasspd_*`, `vfpclassps_*`, `vfpclasssd`, `vfpclassss`.

The test module defines many `#[simd_test]` functions covering APIs from both this chunk and earlier chunks of the same file. Tests before roughly line 10241 exercise earlier bitwise, broadcast, extract/insert, conversion, integer multiply, mask-register, and mov-mask wrappers. Tests from roughly 10241 onward exercise the range, reduce, and fpclass wrappers defined in or adjacent to this chunk.

## Control Flow

The wrappers are shallow and mostly follow three patterns:

- Unmasked forms validate immediates and delegate to mask forms with an undefined or zero source plus an all-ones mask. For example reduce wrappers use `_mm*_undefined_*()` for passthrough lanes, while range wrappers use zero vectors where the all-ones mask makes the source irrelevant.
- Maskz forms validate immediates and delegate to mask forms with an all-zero source so masked-off elements become zero.
- Mask forms perform the actual unsafe call: convert `__m128*`/`__m256*`/`__m512*` values to lane vectors with `as_f32x*` or `as_f64x*`, call the matching LLVM intrinsic, and `transmute` the returned lane vector into the public SIMD wrapper type.

Range wrappers use 4-bit `IMM8` controls. Lower two bits choose min/max/absolute-min/absolute-max, and upper two bits control sign behavior. Round variants also accept `SAE` and call 512-bit or scalar LLVM intrinsics with explicit suppress-all-exceptions/rounding control. Non-round variants pass `_MM_FROUND_CUR_DIRECTION` to the LLVM intrinsic where a rounding/SAE operand is still required.

Reduce wrappers use 8-bit `IMM8` controls and optionally `SAE`. Packed 128/256-bit variants require `avx512dq,avx512vl` and call no-SAE 128/256 LLVM intrinsics. Packed 512-bit and scalar round variants include an explicit `SAE` operand. Scalar reduce/range variants preserve upper lanes from operand `a` according to the Intel operation semantics while only computing or masking the low element.

FP-class wrappers either call the LLVM fpclass intrinsic directly or compute masking in Rust with bitwise `& k1`. Packed mask wrappers are pure result-mask filters. Scalar mask wrappers call LLVM masked scalar fpclass intrinsics directly; scalar unmasked wrappers delegate with `0xff`.

The tests are straight-line assertions. Each test constructs vectors or masks, calls one intrinsic variant, builds the expected value, and compares with `assert_eq_m*` helpers or `assert_eq_const`. The `#[simd_test(enable = "...")]` attribute controls CPU feature gating for each test.

## State

There is no persistent runtime state in the production wrappers. State is carried entirely through vector values, mask arguments, const generic immediates, target-feature attributes, and MXCSR rounding state when `_MM_FROUND_CUR_DIRECTION` is passed.

Important state details:

- Const generics are part of the API contract. `static_assert_uimm_bits!(IMM8, 4)` is used for range controls, `static_assert_uimm_bits!(IMM8, 8)` for reduce/fpclass controls, `static_assert_sae!(SAE)` for SAE-only operands, and earlier conversion wrappers use rounding assertion macros through LLVM bindings declared here.
- Mask width depends on lane count: `__mmask8` for double packed up to 512-bit and single packed up to 256-bit, `__mmask16` for 512-bit single packed operations.
- Masked-off lanes in mask forms come from `src`; masked-off lanes in maskz forms come from zero vectors. For unmasked wrappers, all mask bits are enabled so any undefined source is not observable if LLVM and hardware obey mask semantics.
- Test constants `OPRND1_64`, `OPRND2_64`, `AND_64`, `ANDN_64`, `OR_64`, `XOR_64`, and 32-bit analogues are fixed bit-pattern float values used to verify bitwise operations defined earlier in the file.

## Dependencies

The chunk depends on Rust core/stdarch infrastructure defined outside this line range:

- SIMD public types and masks: `__m128`, `__m128d`, `__m128i`, `__m256`, `__m256d`, `__m256i`, `__m512`, `__m512d`, `__m512i`, `__mmask8`, `__mmask16`.
- Lane vector types: `f32x4`, `f32x8`, `f32x16`, `f64x2`, `f64x4`, `f64x8`, `i64x2`, `i64x4`, `i64x8`, `u64x2`, `u64x4`, `u64x8`.
- Constructors and helpers from earlier chunks or imported x86 modules: `_mm*_set*`, `_mm*_undefined_*`, `_MM_FROUND_*`, `static_assert_*` macros, `assert_instr`, `#[target_feature]`, `#[rustc_legacy_const_generics]`, `#[stable]`, `simd_test`, and assertion helpers such as `assert_eq_m512`.
- LLVM intrinsic names from `#[link_name = "llvm.x86.avx512..."]`. Correctness depends on LLVM preserving the declared ABI, lane ordering, mask semantics, and immediate operand interpretation.
- Public wrappers earlier in the file call conversion LLVM bindings declared in this chunk, so this extern block is a cross-file-section dependency for code above the chunk as well as for code in the chunk.

## Risks And Edge Cases

- The chunk starts inside `_mm_range_ps`; a merged report must include line 5437 from the previous chunk to document that function signature and attributes cleanly.
- Most wrappers use `unsafe { transmute(...) }`. This relies on exact layout equivalence between public SIMD wrapper types and lane vector types. Any type-layout or ABI drift would affect many functions at once.
- Unmasked wrappers that seed `src` with `_mm*_undefined_*()` rely on full all-ones masks. A mask-width mismatch, wrong all-ones constant, or LLVM mask interpretation bug could expose undefined lane values.
- Immediate validation is compile-time only through const generics/macros. The wrappers do not perform runtime validation and intentionally cannot accept dynamic immediates.
- Round/reduce comments list rounding choices under `IMM8`, while `SAE` is a separate const parameter in round forms. The hardware encoding combines operation bits and rounding/exception bits in subtle ways, so documentation and tests need to stay aligned with Intel and LLVM semantics.
- Scalar range/reduce semantics are easy to get wrong: the low lane is operated on, masked, or zeroed, while upper lanes are copied from `a` rather than `src` in some Intel scalar instructions. The tests cover representative masked-off low-lane behavior but do not exhaust upper-lane edge cases for every wrapper.
- FP-class tests mainly use infinity and selected masks (`0x18`). Other categories such as QNaN, SNaN, denormal, signed zero, and negative finite values are documented but not exhaustively tested here.
- The test module is large and covers many earlier APIs. Failures in this chunk's test module are not necessarily attributable to wrappers defined in this line range.

## Unresolved Cross-Chunk References

- `_mm_range_ps` begins at line 5437, just before this chunk. Its signature and attributes must be resolved from the previous chunk even though its body is visible here.
- The packed double range wrappers, 512-bit range-round wrappers, bitwise wrappers, broadcast/extract/insert wrappers, conversion wrappers, mask-register wrappers, mov-mask wrappers, and multiply wrappers tested here are defined before line 5438.
- Imports and type aliases at the top of `avx512dq.rs` are outside this chunk. They determine which architecture helpers, macros, vector lane types, and assertion utilities are in scope.
- The LLVM extern block declarations serve wrappers both above and within this chunk. A complete per-file report should connect each earlier conversion wrapper to the matching `vcvt*`/`vcvtt*` binding declared here.
- Target-feature availability and stabilization context are encoded on each wrapper, but the broader module-level gating and crate feature organization are outside this slice.

