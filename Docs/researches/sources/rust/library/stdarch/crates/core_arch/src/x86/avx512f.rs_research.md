# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/avx512f.rs

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_d09b21cb1694_0001: lines 1-4722
- chunk_788642d3667b_0002: lines 4723-9577
- chunk_a63d5590ce5b_0003: lines 9578-14625
- chunk_e9c6f75f9dcf_0004: lines 14626-19935
- chunk_1e28b9499359_0005: lines 19936-25226
- chunk_10f3d6f43d61_0006: lines 25227-30505
- chunk_f40bb13673ea_0007: lines 30506-35614
- chunk_ee7dc3c59400_0008: lines 35615-40576
- chunk_dc6bd4cd9775_0009: lines 40577-45933
- chunk_c61af738cd96_0010: lines 45934-52877
- chunk_3d5a05ceab67_0011: lines 52878-60125
- chunk_4be880c00f95_0012: lines 60126-62626

## Synthesized Findings

### chunk_d09b21cb1694_0001 lines 1-4722

# Chunk Research: chunk_d09b21cb1694_0001

Source: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512f.rs`
Line range: 1-4722

## Scope

This chunk opens the AVX-512F x86 intrinsic wrapper module and covers the first large block of public intrinsics through `_mm512_maskz_fnmadd_ps`. The implementation is almost entirely stateless, inline wrapper code that maps Intel intrinsic APIs onto Rust SIMD vector operations, target-feature-gated functions, and test-time instruction assertions.

The imported dependencies at the top are broad for the full oversized file: `arch::asm`, `core_arch::{simd::*, x86::*}`, `intrinsics::simd::*`, `fmaf32`, `fmaf64`, `mem`, `ptr`, `core::hint::unreachable_unchecked`, and test-only `stdarch_test::assert_instr`. Within this chunk, the dominant dependencies are SIMD vector aliases and helpers (`i32x16`, `f64x8`, `simd_add`, `simd_select_bitmask`, etc.), x86 vector types (`__m512`, `__m512d`, `__m512i`, `__m256*`, `__m128*`), mask types (`__mmask16`, `__mmask8`), existing lower-width intrinsics from other x86 modules, and LLVM/platform intrinsics such as `vmaxps`, `vminpd`, and `simd_fma`.

## APIs Covered

The exported APIs in this chunk are AVX-512F base intrinsics plus AVX-512VL masked 256-bit and 128-bit variants:

- Absolute value: `_mm512_abs_epi32`, `_mm512_abs_epi64`, 256-bit/128-bit masked variants for integer lanes, and `_mm512_abs_ps`/`_mm512_abs_pd` plus masked forms for full-width floating lanes.
- Masked moves: `_mm{512,256,}_mask[z]_mov_epi32`, `_mm{512,256,}_mask[z]_mov_epi64`, `_mm{512,256,}_mask[z]_mov_ps`, and `_mm{512,256,}_mask[z]_mov_pd`.
- Addition and subtraction: signed integer 32/64-bit, `ps`, and `pd` forms, with full-width unmasked APIs plus lower-width masked and zero-masked forms.
- Multiplication and division: signed low-32-to-64 multiply (`mul_epi32`), 32-bit low multiply (`mullo_epi32`), emulated 64-bit low multiply (`mullox_epi64`, 512-bit only in this chunk), unsigned low-32-to-64 multiply (`mul_epu32`), floating multiply/divide for `ps`/`pd`, and mask/zero-mask variants.
- Min/max: signed and unsigned integer min/max for 32/64-bit lanes, floating min/max for `ps`/`pd`, and lower-width masked variants.
- Square root: `sqrt_ps`/`sqrt_pd` full-width and lower-width masked/zero-masked forms.
- Fused operations: `fmadd`, `fmsub`, `fmaddsub`, `fmsubadd`, and the beginning of `fnmadd` for `ps`/`pd` width families. The chunk ends after `_mm512_maskz_fnmadd_ps`, so the `fnmadd` family continues in the next chunk.

Most public functions are marked `#[inline]`, `#[target_feature(enable = "avx512f")]` for 512-bit AVX-512F forms, or `#[target_feature(enable = "avx512f,avx512vl")]` for 128/256-bit VL forms. Stable APIs use `#[stable(feature = "stdarch_x86_avx512", since = "1.89")]`. Many pure SIMD wrappers are `pub const fn` and carry `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`; floating min/max and sqrt wrappers that call non-const backend intrinsics are plain `pub fn`.

## Control Flow

There is no module-level mutable control flow. Each intrinsic is a straight-line wrapper inside a small `unsafe` block:

- Unmasked operations reinterpret input vector types into typed lane vectors with methods such as `as_i32x16`, `as_f64x8`, or `as_u64x8`, apply one SIMD operation, then convert back with `transmute` or `.as_m512i()`.
- Merge-masked APIs compute the operation result first, then call `simd_select_bitmask(k, computed, src)` so unset mask lanes retain `src`.
- Zero-masked APIs compute the operation result first, then select against the appropriate zero vector (`i32x16::ZERO`, `f32x8::ZERO`, `_mm512_setzero_ps()`, etc.).
- 512-bit full operations often define the canonical implementation, while 256-bit and 128-bit AVX-512VL masked functions call existing lower-width intrinsics such as `_mm256_add_ps`, `_mm_mul_epi32`, `_mm_min_pd`, or `_mm_fmadd_ps`.
- Fused mask forms have operand-specific merge semantics: `mask_*` variants usually preserve `a` on inactive lanes, `mask3_*` variants preserve `c`, and `maskz_*` variants preserve zero.

The only nontrivial lane selection logic is in alternating fused add/sub operations. `fmaddsub` and `fmsubadd` compute both `add = a*b + c` and `sub = a*b - c` via `simd_fma`, then use `simd_shuffle!` to interleave lanes according to Intel's alternating add/sub semantics. For example, 512-bit `ps` uses 16-lane shuffles; 512-bit `pd` uses 8-lane shuffles.

## State

This chunk has no persistent state, no globals, no heap allocation, and no I/O. All state is transient vector values inside function bodies. Semantically important transient state includes:

- Mask bits supplied as `__mmask16` for 16 x 32-bit lanes and `__mmask8` for 8 x 64-bit lanes or lower-width VL operations.
- Typed lane views created from opaque vector types before arithmetic or selection.
- Zero vectors used as inactive-lane replacements for `maskz` functions.
- Intermediate fused-operation values (`add`, `sub`) used only for alternating fused add/sub results.

## Dependencies And Lowering

The wrappers depend on Rust's platform-intrinsics layer to lower generic SIMD operations to the expected x86 instructions. Test-only `assert_instr` attributes document and verify intended machine instruction families such as `vpabsd`, `vmovdqa32`, `vpaddd`, `vpmuldq`, `vdivps`, `vmaxps`, `vminpd`, `vsqrtps`, and fused `vfmadd`/`vfmsub*` instruction families.

Integer operations use generic SIMD arithmetic/comparison helpers (`simd_add`, `simd_sub`, `simd_mul`, `simd_imax`, `simd_umin`, etc.). Floating add/sub/mul/div wrappers use generic SIMD operations where simple IEEE arithmetic is sufficient. Floating min/max deliberately call backend intrinsics (`vmaxps`, `vmaxpd`, `vminps`, `vminpd`) with `_MM_FROUND_CUR_DIRECTION`, likely to preserve x86 min/max NaN and signed-zero behavior rather than Rust's generic min/max semantics.

Some functions delegate outside this file chunk:

- Existing SSE/AVX functions such as `_mm256_abs_epi32`, `_mm_abs_epi32`, `_mm256_mullo_epi32`, `_mm_div_pd`, `_mm_fmadd_pd`, and setzero helpers come from `core_arch::x86::*` imports or other sections of stdarch.
- `simd_fma`, `simd_fsqrt`, `simd_fabs`, `simd_select_bitmask`, `simd_shuffle!`, and vector lane aliases come from `core_arch::simd` and `intrinsics::simd`.
- `vmaxps`, `vminps`, `vmaxpd`, and `vminpd` are low-level x86 intrinsic bindings not defined in this chunk.

## Behavior Notes

Integer absolute value is implemented as a lane-wise comparison against zero followed by negation for negative lanes. This matches two's-complement wrapping behavior for the minimum signed value, where the result remains the same bit pattern.

Signed low-32-to-64 multiply (`_mm512_mul_epi32`) extracts the low signed 32-bit value from each 64-bit lane through casts, sign-extends to 64-bit lanes, and multiplies. Unsigned low-32-to-64 multiply masks each 64-bit lane with `u32::MAX` before multiplication. `mullo_epi32` keeps only the low 32 bits by doing 32-bit SIMD multiplication. `mullox_epi64` uses generic 64-bit SIMD multiply and includes documentation warning that it may lower to a sequence rather than a native single instruction.

Floating sqrt wrappers are not const and call `simd_fsqrt`; zero-masked variants use setzero helpers rather than typed `ZERO` constants for some vector widths. Floating min/max wrappers are also not const because they use explicit x86 backend min/max intrinsics.

## Risks

- Mask-width correctness is central. `__mmask16` is used for 16 x 32-bit `ps`/`epi32` lanes; `__mmask8` is used for 8 x 64-bit `pd`/`epi64` lanes and all 128/256-bit AVX-512VL wrappers. A wrong mask type would silently change lane selection behavior or API compatibility.
- Const wrappers contain `unsafe` transmute/reinterpretation. Their correctness depends on vector lane types having exactly the expected layout and width.
- Floating min/max cannot be naively rewritten to generic Rust comparisons without risking observable differences for NaN, signed zero, and exception/rounding behavior.
- The alternating fused operations are shuffle-sensitive. Any lane-index change in `fmaddsub`/`fmsubadd` would swap add/sub parity and produce valid-looking but wrong results.
- Fused operations use `simd_fma` plus negated operands for subtracting forms. This preserves fused semantics but depends on backend lowering and on negation being applied to the intended operand (`c` for `fmsub`, `a` for `fnmadd`).
- Lower-width masked wrappers rely on preexisting 128/256-bit unmasked implementations outside this chunk. Bugs or target-feature requirements in those dependencies affect this chunk's APIs.
- `assert_instr` comments for fused operations acknowledge that different compilers/backends may choose different operand-order encodings or even an equivalent `vfmadd` spelling for a subtracting operation. Tests should check semantic instruction family expectations rather than overly specific encodings.

## Unresolved Cross-Chunk References

- The file continues immediately after line 4722 with `_mm512_mask3_fnmadd_ps`; the `fnmadd` family is incomplete in this chunk and must be resolved with the next chunk.
- Imports `asm`, `fmaf32`, `fmaf64`, `mem`, `ptr`, and `unreachable_unchecked` are not materially used in lines 1-4722 and are likely consumed by later sections of `avx512f.rs`.
- Many delegated lower-width APIs (`_mm256_*`, `_mm_*`) are defined outside this chunk or earlier/later in other x86 source files. Their exact target-feature annotations and semantics are cross-file dependencies.
- The backend intrinsic definitions for `vmaxps`, `vminps`, `vmaxpd`, `vminpd`, and constants such as `_MM_FROUND_CUR_DIRECTION` are outside this chunk.
- Test coverage referenced by `#[cfg_attr(test, assert_instr(...))]` is macro-driven and external to this source chunk.


### chunk_788642d3667b_0002 lines 4723-9577

# Chunk Research: chunk_788642d3667b_0002

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512f.rs`  
Line range: 4723-9577

## Scope

This chunk is a large middle slice of the AVX-512F Rust intrinsic wrapper module. It starts with the closing brace of a wrapper defined in the previous chunk, then defines 242 public intrinsic wrappers beginning in this range. The visible APIs are mostly pure lane-wise SIMD wrappers for fused floating-point arithmetic, reciprocal/reciprocal-square-root approximations, exponent and mantissa extraction, round/scale/fixup operations, ternary logic, and embedded-rounding arithmetic/FMA variants.

The file is a flat intrinsic facade: each public function is `#[inline]`, target-feature-gated, and maps Rust architecture wrapper types such as `__m512`, `__m512d`, `__m512i`, `__m256`, `__m256d`, `__m256i`, `__m128`, `__m128d`, and `__m128i` onto raw SIMD lane vectors or LLVM x86 intrinsic declarations.

## APIs Defined

Fused negative multiply-add/subtract wrappers:

- `_mm512_mask3_fnmadd_ps`, 256-bit and 128-bit `fnmadd_ps` mask/maskz/mask3 forms, and 512/256/128-bit `fnmadd_pd` forms.
- 512/256/128-bit `fnmsub_ps` and `fnmsub_pd` forms, including mask, maskz, and mask3 variants.
- These use `simd_fma(simd_neg(a), b, c)` for `fnmadd` and `simd_fma(simd_neg(a), b, simd_neg(c))` for `fnmsub`; masked variants merge with `a`, `c`, or zero depending on Intel's mask convention.

Approximation and decomposition wrappers:

- `_mm{512,256,}_rcp14_{ps,pd}` plus mask and maskz forms.
- `_mm{512,256,}_rsqrt14_{ps,pd}` plus mask and maskz forms.
- `_mm{512,256,}_getexp_{ps,pd}` plus mask and maskz forms.
- `_mm{512,256,}_roundscale_{ps,pd}` plus mask and maskz forms using const `IMM8`.
- `_mm{512,256,}_scalef_{ps,pd}` plus mask and maskz forms.
- `_mm{512,256,}_getmant_{ps,pd}` plus mask and maskz forms using const mantissa normalization and sign controls.

Immediate-controlled fixup and ternary logic wrappers:

- `_mm{512,256,}_fixupimm_{ps,pd}` plus mask and maskz forms. These take const `IMM8`, convert the integer control operand to `i32` or `i64` lane vectors, and dispatch to `vfixupimm*` or zero-masking `vfixupimm*z*` intrinsics.
- `_mm{512,256,}_ternarylogic_epi32` and `_mm{512,256,}_ternarylogic_epi64` plus mask and maskz forms. These constrain const `IMM8` to 8 bits and call `vpternlogd*` or `vpternlogq*`; mask forms select between the ternary result and `src`, while maskz forms select zero for inactive lanes.

Embedded-rounding 512-bit arithmetic wrappers:

- `_mm512_{add,sub,mul,div}_round_{ps,pd}` plus mask and maskz forms.
- `_mm512_sqrt_round_{ps,pd}` plus mask and maskz forms.
- `_mm512_fmadd_round_{ps,pd}`, `_mm512_fmsub_round_{ps,pd}`, `_mm512_fmaddsub_round_{ps,pd}`, and `_mm512_fmsubadd_round_{ps,pd}` plus mask, maskz, and mask3 forms visible up to `_mm512_maskz_fmsubadd_round_pd`.
- These use const `ROUNDING`, validate it with `static_assert_rounding!`, and call rounded LLVM intrinsic helpers such as `vaddps`, `vdivpd`, `vsqrtps`, `vfmadd132psround`, `vfmaddsubpdround`, or a negated-`c` variant for subtract/add semantics.

The final visible lines are only the documentation and attributes for `_mm512_mask3_fmsubadd_round_pd`; its signature and body are outside this chunk.

## Control Flow

There is no branching-heavy runtime control flow. Each wrapper follows one of a few straight-line patterns:

- Convert wrapper values into raw lane vectors using methods such as `as_f32x16`, `as_f64x8`, `as_i32x16`, `as_i64x8`, `as_f32x8`, `as_f64x4`, `as_f32x4`, or `as_f64x2`.
- Validate const operands with `static_assert_uimm_bits!(..., 8)`, `static_assert_uimm_bits!(NORM, 4)`, `static_assert_uimm_bits!(SIGN, 2)`, or `static_assert_rounding!(ROUNDING)`.
- Call a portable SIMD helper (`simd_fma`, `simd_neg`, `simd_select_bitmask`) or a specific LLVM-backed AVX-512 intrinsic wrapper (`vrcp14ps`, `vrndscaleps256`, `vscalefpd128`, `vfixupimmps`, `vpternlogq`, `vgetmantpd`, `vaddps`, `vfmaddsubpsround`, etc.).
- Convert raw lane vectors back to public architecture types with `transmute` where needed.

Masking has a consistent lane-wise flow:

- Full-width forms pass all-lane mask literals such as `0b11111111_11111111`, `0b11111111`, `0b00001111`, or `0b00000011`.
- Merge-mask forms preserve either `src`, `a`, or `c`, depending on the Intel intrinsic family. For example normal mask FMA forms preserve `a`, while mask3 forms preserve `c`.
- Zero-mask forms use `f32x*::ZERO`, `f64x*::ZERO`, integer zero vectors, or `_mm*_setzero_*()` helpers as the inactive-lane value.
- For 512-bit `ps` operations masks are `__mmask16`; for 512-bit `pd` and most 128/256-bit forms masks are `__mmask8`.

## State And Data Effects

The visible wrappers do not mutate Rust-visible state, allocate, dereference pointers, or access global data. Their state is entirely per-call:

- Input vectors and masks are passed by value.
- Const generic immediates encode rounding, fixup, ternary-logic, and mantissa-control behavior.
- Temporary raw lane vectors hold converted inputs and results before returning.
- Rounding-mode forms depend on the requested immediate; documentation notes `_MM_FROUND_CUR_DIRECTION` can use `MXCSR.RC` for current-direction rounding.

The main externally visible effects are CPU floating-point semantics: approximate reciprocal accuracy, exception behavior, MXCSR rounding-mode interaction for current-direction rounding, and hardware-specific NaN/signed-zero behavior are delegated to the corresponding AVX-512 instructions.

## Dependencies

This chunk depends on the surrounding module imports and definitions outside the line range:

- Public x86 SIMD wrapper types and mask types: `__m512`, `__m512d`, `__m512i`, `__m256`, `__m256d`, `__m256i`, `__m128`, `__m128d`, `__m128i`, `__mmask8`, and `__mmask16`.
- Raw SIMD lane types and constants: `f32x16`, `f32x8`, `f32x4`, `f64x8`, `f64x4`, `f64x2`, `i32x16`, `i32x8`, `i32x4`, `i64x8`, `i64x4`, and `i64x2`.
- Helper operations: `transmute`, `simd_fma`, `simd_neg`, `simd_select_bitmask`, `_mm*_setzero_ps`, `_mm*_setzero_pd`, and the `as_*` lane-conversion methods on wrapper types.
- Immediate validation macros and constants: `static_assert_uimm_bits!`, `static_assert_rounding!`, `_MM_FROUND_CUR_DIRECTION`, `_MM_MANTISSA_NORM_ENUM`, and `_MM_MANTISSA_SIGN_ENUM`.
- LLVM-backed x86 intrinsic bindings declared elsewhere in the same file, including the `vrcp14*`, `vrsqrt14*`, `vgetexp*`, `vrndscale*`, `vscalef*`, `vfixupimm*`, `vpternlog*`, `vgetmant*`, arithmetic-rounding, and FMA-rounding helper functions.
- Test-only `assert_instr` annotations verify expected lowering mnemonics such as `vfnmadd`, `vfnmsub`, `vrcp14ps`, `vrndscaleps`, `vfixupimmps`, `vpternlogd`, `vgetmantpd`, `vaddps`, and `vfmsubadd`.

Target features are part of the API contract. Full 512-bit wrappers require `#[target_feature(enable = "avx512f")]`; 128-bit and 256-bit forms in this chunk generally require `#[target_feature(enable = "avx512f,avx512vl")]`. Many early FMA wrappers are also marked `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`, while immediate-controlled wrappers use `#[rustc_legacy_const_generics(...)]`.

## Risks And Invariants

- Lane width and mask width must stay aligned. A wrong fallback vector or mask type can silently preserve or zero the wrong lanes.
- Merge source choice is semantic API surface. `_mask_` forms often preserve `a` or `src`, while `_mask3_` forms preserve `c`; swapping these would compile but violate Intel intrinsic behavior.
- Immediate operands must remain compile-time constrained. `IMM8`, `NORM`, `SIGN`, and `ROUNDING` validation prevents invalid instruction encodings and must match the intrinsic guide bit widths.
- Several subtract and negative fused forms are synthesized by negating operands and calling add-style FMA helpers. This relies on LLVM lowering to preserve fused operation semantics and acceptable instruction mnemonic variants; comments note that different compilers may emit different FMA mnemonics.
- Approximate reciprocal and reciprocal-square-root wrappers intentionally expose hardware approximation behavior with limited precision guarantees. They must not be treated as exact division or square root.
- `transmute` and wrapper `as_*` conversions depend on stable ABI/layout equivalence between public architecture types and raw SIMD lane vectors.
- Documentation comments use Intel intrinsic descriptions and links. Keeping Rust signatures, mask argument order, const-generic positions, and fallback semantics aligned with those docs is critical because these functions are public stable APIs.

## Unresolved Cross-Chunk References

- Line 4723 closes a function that began before this chunk; the preceding wrapper and its documentation are not visible here.
- `_mm512_mask3_fnmadd_ps` is visible, but the base `_mm512_fnmadd_ps` and other 512-bit `fnmadd_ps` variants it calls or complements are defined before this chunk.
- Many helper functions called here, including `_mm256_fnmadd_ps`, `_mm_fnmsub_pd`, `_mm512_setzero_ps`, and the LLVM intrinsic declarations for `v*` helpers, are outside this line range.
- The chunk ends at line 9577 after the attributes for `_mm512_mask3_fmsubadd_round_pd`; its function signature and body are in the following chunk.
- Tests for these wrappers, module imports, type aliases, constants, and macro definitions are outside this chunk and must be resolved by adjacent chunk reports or the final per-file merge.


### chunk_a63d5590ce5b_0003 lines 9578-14625

# Chunk Research: chunk_a63d5590ce5b_0003

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512f.rs`  
Line range: 9578-14625

## Scope Summary

This chunk is a large AVX-512F Rust `core_arch` intrinsic wrapper segment. It covers the tail of a fused multiply-subtract-add rounding intrinsic, then complete groups of AVX-512 floating-point arithmetic/rounding helpers, float/integer conversion helpers, integer widening helpers, truncating narrowing helpers, and saturating narrowing helpers. The requested range ends on the signature of `_mm_cvtusepi64_epi32`, so that final intrinsic body is outside this chunk.

The visible API surface contains 202 `pub fn` signatures, including 118 `pub const fn` wrappers marked with `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`. All visible wrappers are stable under `#[stable(feature = "stdarch_x86_avx512", since = "1.89")]`, inline, and guarded by either `#[target_feature(enable = "avx512f")]` for 512-bit AVX-512F forms or `#[target_feature(enable = "avx512f,avx512vl")]` for 128/256-bit AVX-512VL forms.

## APIs And Families

The chunk exposes the following public intrinsic families:

- FMA rounding tail and negative FMA groups at lines 9578-10013: `_mm512_mask3_fmsubadd_round_pd`, `_mm512_fnmadd_round_{ps,pd}`, `_mm512_mask_fnmadd_round_{ps,pd}`, `_mm512_maskz_fnmadd_round_{ps,pd}`, `_mm512_mask3_fnmadd_round_{ps,pd}`, and analogous `_mm512_fnmsub_round_{ps,pd}` forms. These use `ROUNDING` const generics and `#[rustc_legacy_const_generics]`.
- Min/max/get exponent/roundscale/scalef/fixup/getmant groups at lines 10017-11083: `_mm512_{max,min}_round_{ps,pd}`, `_mm512_getexp_round_{ps,pd}`, `_mm512_roundscale_round_{ps,pd}`, `_mm512_scalef_round_{ps,pd}`, `_mm512_fixupimm_round_{ps,pd}`, and `_mm512_getmant_round_{ps,pd}`, with mask and maskz variants where exposed.
- Floating-point to integer and float-width conversion groups at lines 11094-11785: `cvtps_epi32`, `cvtps_epu32`, `cvtps_pd`, `cvtpslo_pd`, `cvtpd_ps`, `cvtpd_epi32`, `cvtpd_epu32`, and `cvtpd_pslo` wrappers for 512-bit base forms plus selected 256/128-bit masked AVX-512VL forms.
- Sign/zero extension families at lines 11795-12832: `cvtepi8_epi{32,64}`, `cvtepu8_epi{32,64}`, `cvtepi16_epi{32,64}`, `cvtepu16_epi{32,64}`, `cvtepi32_epi64`, and `cvtepu32_epi64`, each with full-width, mask, and maskz variants across 512/256/128-bit widths where Intel exposes them.
- Integer to floating-point conversion families at lines 12847-13290: `cvtepi32_ps`, `cvtepi32_pd`, `cvtepu32_ps`, `cvtepu32_pd`, plus `cvtepi32lo_pd` and `cvtepu32lo_pd`. These use `simd_cast` and, for low-half variants, `simd_shuffle!` to select lower lanes.
- Truncating narrowing integer conversions at lines 13300-13855: `cvtepi32_epi16`, `cvtepi32_epi8`, `cvtepi64_epi32`, `cvtepi64_epi16`, and `cvtepi64_epi8`, with full, mask, and maskz variants. Some 512/256 forms are const and implemented with `simd_cast`; some 128 or byte-narrowing forms delegate to backend `vpmov*` intrinsics and are non-const.
- Signed saturating narrowing conversions at lines 13866-14352: `cvtsepi32_epi16`, `cvtsepi32_epi8`, `cvtsepi64_epi32`, `cvtsepi64_epi16`, and `cvtsepi64_epi8`, with mask/maskz forms, implemented through `vpmovs*` backend intrinsics.
- Unsigned saturating narrowing conversions at lines 14361-14625: `cvtusepi32_epi16`, `cvtusepi32_epi8`, and the start of `cvtusepi64_epi32`. The `_mm_cvtusepi64_epi32` declaration is visible at the final line, but its implementation continues in the next chunk.

Test instruction assertions in this chunk cover `vfmsubadd`, `vfnmadd`, `vfnmsub`, `vmax*`, `vmin*`, `vgetexp*`, `vrndscale*`, `vscalef*`, `vfixupimm*`, `vgetmant*`, `vcvt*`, and `vpmov*` instruction families. These assertions are compile-time test metadata and do not affect release behavior.

## Control Flow

There is no data-dependent branching, looping, allocation, I/O, or mutable global state. Each intrinsic wrapper follows one of a small number of straight-line patterns:

1. Validate const generic immediates with macros such as `static_assert_rounding!`, `static_assert_sae!`, `static_assert_uimm_bits!`, or `static_assert_mantissas_sae!`.
2. Convert public wrapper types such as `__m512`, `__m512d`, and `__m512i` into lane vector views using helpers like `.as_f32x16()`, `.as_f64x8()`, `.as_i32x16()`, `.as_u32x8()`, or related accessors.
3. Call a lower-level LLVM/platform intrinsic wrapper, perform a portable SIMD operation such as `simd_cast`/`simd_shuffle!`, or compose a result using an existing same-family wrapper.
4. Apply mask behavior either by passing a passthrough vector and mask into a backend intrinsic or by computing an unmasked result and combining it with `simd_select_bitmask`.
5. Reinterpret the vector result back to the public intrinsic return type with `transmute` or `.as_m128()`/`.as_m128i()` conversion helpers.

Masking conventions are consistent across the chunk. `mask` forms preserve the supplied `src` vector for inactive mask lanes. `maskz` forms use a zero vector for inactive lanes. `mask3` FMA forms preserve the third FMA operand (`c`) for inactive lanes rather than the first source operand.

## State And Data Semantics

The functions are pure SIMD value transformations from the Rust caller's perspective. They do not mutate software state, but the generated machine instructions may interact with floating-point status behavior according to the instruction and rounding/SAE mode:

- `ROUNDING` const generics select AVX-512 embedded rounding or current MXCSR direction, and `static_assert_rounding!` restricts accepted values.
- `SAE` const generics control suppress-all-exceptions behavior for min/max/getexp/roundscale/fixup/getmant style wrappers, with validation through `static_assert_sae!` or `static_assert_mantissas_sae!`.
- `IMM8`, `NORM`, and `SIGN` const generics are immediate fields consumed by roundscale, fixup, and getmant operations. `getmant` combines `SIGN << 2 | NORM` before calling `vgetmant*`.
- Floating-point to integer conversion wrappers use `_MM_FROUND_CUR_DIRECTION` in the backend calls visible here, so rounding follows the current MXCSR rounding direction rather than a wrapper-specific immediate.
- Truncating narrowing wrappers intentionally discard high bits; signed and unsigned saturating wrappers clamp to the destination signed/unsigned range.

Several wrappers are safe `pub fn` even though they contain internal `unsafe` blocks. The safety boundary is the target-feature requirement encoded by `#[target_feature]`; callers must only execute them where the required CPU features are available according to Rust's target-feature rules.

## Dependencies

Visible dependencies include:

- Public x86 SIMD wrapper types and masks: `__m512`, `__m512d`, `__m512i`, `__m256`, `__m256d`, `__m256i`, `__m128`, `__m128d`, `__m128i`, `__mmask16`, and `__mmask8`.
- Portable SIMD lane vector types and constants: `f32x16`, `f64x8`, `f32x8`, `f32x4`, `f64x4`, `f64x2`, `i8x16`, `i16x16`, `i32x16`, `i32x8`, `i32x4`, `i64x8`, `i64x4`, `i64x2`, `u8x16`, `u16x16`, `u16x8`, `u32x16`, `u32x8`, `u32x4`, `u64x8`, and `u64x4`.
- Core SIMD helpers and macros: `transmute`, `simd_select_bitmask`, `simd_neg`, `simd_cast`, `simd_shuffle!`, and type accessor methods such as `.as_i32x16()` or `.as_f64x8()`.
- Immediate validation macros: `static_assert_rounding!`, `static_assert_sae!`, `static_assert_uimm_bits!`, and `static_assert_mantissas_sae!`.
- Zero constructors and cast helpers defined elsewhere in the file/module, including `_mm512_setzero_ps`, `_mm512_setzero_pd`, `_mm512_castps512_ps256`, and `_mm512_castpd512_pd256`.
- Backend intrinsics declared elsewhere, including `vfmadd132*round`, `vfmaddsubpdround`, `vmax*`, `vmin*`, `vgetexp*`, `vrndscale*`, `vscalef*`, `vfixupimm*`, `vgetmant*`, `vcvt*`, and `vpmov*` variants.
- Test-only `assert_instr` infrastructure that checks expected instruction lowering for these wrappers.

## Risks And Invariants

- The chunk begins and ends at non-semantic boundaries. The first visible item is an attribute and body for a function whose documentation and signature begin before line 9578; the last visible item is only the signature of `_mm_cvtusepi64_epi32`.
- Immediate validation is part of the API contract. Removing or weakening `static_assert_*` calls could let invalid AVX-512 immediate encodings reach backend intrinsics.
- Mask lane width must match the destination vector lane count. The code alternates between `__mmask16` for 16-lane 32-bit or byte result forms and `__mmask8` for 8-lane 64-bit, 8-lane 16-bit, or lower-width AVX-512VL forms. A wrong mask width would silently corrupt lane selection or instruction encoding.
- Mask source semantics vary by intrinsic family. Most `mask` wrappers preserve explicit `src`; FMA `mask` variants often preserve operand `a`; `mask3` variants preserve operand `c`; zero masks use typed zero vectors. Reviewers should not mechanically rewrite all masked forms to one pattern.
- Some wrappers delegate mask behavior directly to backend `vcvt*`/`vpmov*` intrinsics, while others synthesize masking with `simd_select_bitmask`. This distinction matters for instruction selection and for const-evaluable wrappers.
- The const/non-const split is deliberate. Many widening/truncating wrappers can be expressed with const-compatible `simd_cast`, but saturating and some 128-bit narrowing wrappers call backend intrinsics and remain non-const.
- Float conversion wrappers use current rounding direction and may be sensitive to MXCSR state at runtime. The Rust wrappers do not expose failure modes for out-of-range or NaN conversion behavior; semantics come from the target instruction.
- Several low-half conversion wrappers use explicit shuffles and casts. Lane index arrays are small but critical; a single wrong index would preserve type correctness while changing architectural lane semantics.
- Documentation URLs and comments mirror Intel intrinsic names, but a few generated docs in this broader file contain typos or older URL forms. Treat docs as descriptive, not as a reason to alter wrapper behavior.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `_mm512_mask3_fmsubadd_round_pd`, including its documentation, attributes before line 9578, and full signature context.
- The following chunk contains the body of `_mm_cvtusepi64_epi32` and the remaining unsigned saturating conversion family after `_mm256_maskz_cvtusepi64_epi32`.
- Definitions of SIMD types, masks, consts such as `_MM_FROUND_CUR_DIRECTION`, target-feature module imports, validation macros, and backend extern intrinsic declarations are outside this line range.
- Neighboring chunks are needed to place these APIs in the complete `avx512f.rs` ordering, especially the FMA family before line 9578 and the rest of the `vpmovus*` saturation wrappers after line 14625.
- Any merged per-file report should reconcile repeated wrapper patterns across chunks so the many `mask`/`maskz` variants are treated as systematic API families rather than unrelated functions.


### chunk_e9c6f75f9dcf_0004 lines 14626-19935

# Chunk Research: chunk_e9c6f75f9dcf_0004

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512f.rs`
Line range: 14626-19935

## Scope and Boundaries

This chunk covers a dense block of AVX-512F Rust intrinsic wrappers. It begins inside the body of `_mm_cvtusepi64_epi32` from the previous chunk, at the final `vpmovusqd128` transmute and closing brace. The first complete API in this chunk is `_mm_mask_cvtusepi64_epi32` at line 14636. The chunk ends after the attributes for `_mm256_ror_epi64`; that function's signature and body begin at line 19937 in the next chunk.

The visible complete exports are 306 public functions. Nearly all are `#[inline]`, `#[target_feature(enable = "avx512f")]` or `#[target_feature(enable = "avx512f,avx512vl")]`, and `#[stable(feature = "stdarch_x86_avx512", since = "1.89")]`. Test-only `assert_instr(...)` attributes bind wrappers to expected x86 instructions such as `vpmovusqd`, `vcvtps2dq`, `vgatherdpd`, `vscatterdps`, `vpcompressd`, `vexpandps`, and `vprolq`.

## API Groups

### Unsigned Saturating Narrow Conversions

Lines 14626-14845 expose AVX-512 unsigned saturating conversions from packed `u64` lanes into narrower integer lanes:

- `_mm_mask_cvtusepi64_epi32` and `_mm_maskz_cvtusepi64_epi32`, plus the preceding tail of `_mm_cvtusepi64_epi32`, target `vpmovusqd128`.
- `_mm512/_mm256/_mm` variants of `cvtusepi64_epi16`, `mask_cvtusepi64_epi16`, and `maskz_cvtusepi64_epi16` target `vpmovusqw`, `vpmovusqw256`, and `vpmovusqw128`.
- `_mm512/_mm256/_mm` variants of `cvtusepi64_epi8`, `mask_cvtusepi64_epi8`, and `maskz_cvtusepi64_epi8` target `vpmovusqb`, `vpmovusqb256`, and `vpmovusqb128`.

Control flow is direct: convert `__m*` wrappers to lane vectors with helpers like `as_u64x8`, pass a source vector or zero vector, apply mask bits, then `transmute` the intrinsic result back to `__m128i`.

### Floating-Point, Integer, and Half-Precision Conversions

Lines 14846-16633 provide conversion wrappers with explicit rounding, SAE, truncation, and mask behavior:

- `cvt_roundps_epi32/epu32`, `cvt_roundpd_epi32/epu32`, `cvt_roundpd_ps`, `cvt_roundps_pd`, `cvt_roundepi32_ps`, and `cvt_roundepu32_ps`.
- Half conversion families: `cvt_roundps_ph`, `cvtps_ph`, `cvt_roundph_ps`, and `cvtph_ps`, including 512-bit full-width and 256/128-bit AVX-512VL masked forms.
- Truncating conversion families: `cvtt_roundps_epi32/epu32`, `cvtt_roundpd_epi32/epu32`, `cvttps_epi32/epu32`, and `cvttpd_epi32/epu32`.

Const generic immediates use `#[rustc_legacy_const_generics(...)]` to preserve Intel intrinsic argument order. `ROUNDING` values are validated by `static_assert_rounding!`, `SAE` by `static_assert_sae!`, extended half-conversion rounding by `static_assert_extended_rounding!`, and 128/256-bit `IMM8` half conversions by `static_assert_uimm_bits!(IMM8, 8)`.

The wrappers mostly call LLVM/stdarch backend intrinsics directly (`vcvtps2dq`, `vcvtps2udq`, `vcvtpd2dq`, `vcvtpd2udq`, `vcvtpd2ps`, `vcvtdq2ps`, `vcvtudq2ps`, `vcvtps2ph`, `vcvtph2ps`, `vcvttps2dq`, `vcvttps2udq`, `vcvttpd2dq`, `vcvttpd2udq`, and 128/256-bit suffixed forms). Some integer-to-float masked forms compute an unmasked conversion and then apply `simd_select_bitmask` against either `src` or a zero vector.

### Constructors and Setters

Lines 16645-16977 implement const vector constructors:

- `_mm512_setzero_pd`, `_mm512_setzero_ps`, `_mm512_setzero`, `_mm512_setzero_si512`, and `_mm512_setzero_epi32` return all-zero vector values using `mem::zeroed()` in a const unsafe block.
- `_mm512_setr_epi32`, `_mm512_set_epi8`, `_mm512_set_epi16`, `_mm512_set_epi64`, and `_mm512_setr_epi64` build lane vectors with `i32x16::new`, `i8x64::from_array`, `i16x32::new`, or `i64x8::new`, then transmute.
- `_mm512_set4_epi32`, `_mm512_set4_ps`, `_mm512_set4_pd`, `_mm512_setr4_epi32`, `_mm512_setr4_ps`, and `_mm512_setr4_pd` repeat a four-element pattern through existing `_mm512_set_*` helpers.

These constructors are `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`, so const use depends on that unstable feature even though the public AVX-512 API itself is stable.

### Gather and Scatter Memory Operations

Lines 16987-18818 define unsafe indexed memory operations. The 512-bit gather families cover `i32` and `i64` indices into `f64`, `f32`, `i32`, and `i64` element arrays, with masked and unmasked variants. The 512-bit scatter families mirror these for stores. Lines 17812-18818 extend the pattern to 256-bit and 128-bit AVX-512VL scatter/gather wrappers.

Every gather/scatter function has a const generic `SCALE` and calls `static_assert_imm8_scale!(SCALE)`, restricting scale to the legal immediate values described in the docs: 1, 2, 4, or 8. Pointers are cast to byte pointers before invoking low-level `vgather*`, `vpgather*`, `vscatter*`, or `vpscatter*` helpers. Masks are passed as `i8`, `i16`, or `__mmask8`/`__mmask16` depending on lane count. Unmasked gathers pass all-active masks such as `-1`; unmasked scatters pass `0xff` or equivalent all-active masks.

These functions are the main stateful APIs in this chunk. Gathers read through raw `*const T` bases; scatters write through raw `*mut T` bases. The wrappers do not perform bounds, alignment, aliasing, provenance, or address-overflow checks. That is why they are declared `pub unsafe fn`.

### Compress, Compress-Store, and Expand

Lines 18827-19478 implement register compress/expand and unsafe compress-store APIs for 32-bit integer, 64-bit integer, single-precision, and double-precision lanes:

- Register `compress` wrappers use `vpcompressd`, `vpcompressq`, `vcompressps`, or `vcompresspd` in 512/256/128-bit forms. Masked forms copy inactive lanes from `src`; maskz forms use zero vectors.
- `compressstoreu` wrappers call `vcompressstored`, `vcompressstoreq`, `vcompressstoreps`, and `vcompressstorepd` in 512/256/128-bit forms. These write only active compressed lanes to unaligned memory and are unsafe raw-pointer stores.
- Register `expand` wrappers use `vpexpandd`, `vpexpandq`, `vexpandps`, and `vexpandpd` in 512/256/128-bit forms. Masked forms copy inactive lanes from `src`; maskz forms zero inactive lanes.

The dataflow is still single-call wrapper logic: reinterpret input vectors with `as_i32x16`, `as_i64x8`, `as_f32x16`, `as_f64x8`, or narrower lane helpers, call the backend intrinsic, then transmute the result to the public vector type.

### Immediate Rotate Wrappers

Lines 19489-19926 expose complete immediate rotate wrappers for 32-bit lanes and the first complete 64-bit rotate subset:

- Complete 32-bit groups: `_mm512/_mm256/_mm_rol_epi32`, their `mask` and `maskz` forms, and matching `_ror_epi32` forms.
- Complete 64-bit left-rotate groups: `_mm512/_mm256/_mm_rol_epi64`, their `mask` and `maskz` forms.
- Complete 512-bit 64-bit right-rotate group: `_mm512_ror_epi64`, `_mm512_mask_ror_epi64`, and `_mm512_maskz_ror_epi64`.

These are `pub const fn`, validate `IMM8` with `static_assert_uimm_bits!(IMM8, 8)`, then lower immediate rotation to the corresponding variable-rotate wrapper by broadcasting the immediate with `_mm512_set1_epi32`, `_mm256_set1_epi32`, `_mm_set1_epi32`, `_mm512_set1_epi64`, `_mm256_set1_epi64x`, or `_mm_set1_epi64x`. The test attributes expect `vprold` or `vprolq`; right rotates are implemented through the existing `rorv` helpers even though the assertion names sometimes reference `vprol*` with transformed immediates.

## Control Flow and State

There is no branching beyond compile-time const assertions and mask behavior inside hardware/backend intrinsics. Function bodies are intentionally thin, generally following one of these patterns:

- Validate a const immediate, convert public vector wrappers to lane vectors, call a backend intrinsic, then `transmute`.
- For writemask forms, pass `src` as the merge vector; for zero-mask forms, pass the matching zero vector.
- For some conversion wrappers without direct masked backend support, compute a full vector and use `simd_select_bitmask` to merge with `src` or zero.
- For memory operations, cast typed base pointers to byte pointers and delegate to gather/scatter/compress-store backend intrinsics.
- For immediate rotates, broadcast `IMM8` and delegate to already-defined variable rotate wrappers.

Mutable program state is only visible through unsafe memory stores in scatter and compress-store wrappers. Floating-point conversion state may depend on MXCSR rounding mode when `_MM_FROUND_CUR_DIRECTION` is used, and SAE/rounding immediates influence exception behavior at the instruction level.

## Dependencies

This chunk depends on public SIMD wrapper types and mask aliases defined elsewhere in the file/module: `__m128`, `__m128d`, `__m128i`, `__m256`, `__m256d`, `__m256i`, `__m512`, `__m512d`, `__m512i`, `__mmask8`, and `__mmask16`.

It also depends on internal lane-vector types and constants such as `i8x64`, `i16x32`, `i32x4`, `i32x8`, `i32x16`, `i64x2`, `i64x4`, `i64x8`, `u8x16`, `u16x8`, `u32x4`, `u32x8`, `u32x16`, `u64x2`, `u64x4`, `u64x8`, `f32x4`, `f32x8`, `f32x16`, `f64x2`, `f64x4`, and `f64x8`.

Backend intrinsic/helper dependencies visible in this chunk include `vpmovusqd128`, `vpmovusqw*`, `vpmovusqb*`, the `vcvt*` conversion family, `vgather*`, `vpgather*`, `vscatter*`, `vpscatter*`, `vpcompress*`, `vcompress*`, `vcompressstore*`, `vpexpand*`, `vexpand*`, and rotate helpers such as `_mm512_rolv_epi32`, `_mm512_maskz_rorv_epi64`, and related 256/128-bit variants.

Macro dependencies include `static_assert_rounding!`, `static_assert_sae!`, `static_assert_extended_rounding!`, `static_assert_uimm_bits!`, `static_assert_imm8_scale!`, and test-only `assert_instr`. General Rust/core dependencies include `transmute`, `mem::zeroed`, const generics, `#[target_feature]`, `#[rustc_legacy_const_generics]`, and `#[rustc_const_unstable]`.

## Risks and Edge Cases

The largest correctness risk is signature-to-instruction correspondence. Many wrappers differ only by lane width, signedness, mask width, and source/zero merge policy. A wrong `as_*x*` conversion, zero vector type, mask width, or backend intrinsic suffix would silently expose the wrong Intel intrinsic semantics.

Gather/scatter/compress-store wrappers carry raw-pointer unsafety. Callers must provide valid bases for every active indexed lane, respect Rust aliasing/provenance rules, and avoid address overflow from `base + index * SCALE`. The wrappers do not guard against invalid masks, out-of-bounds indices, unaligned-but-invalid addresses, or overlapping stores.

Rounding and SAE wrappers rely on const assertions. If an accepted immediate does not match the legal Intel encoding for the target instruction, the generated instruction could round incorrectly or suppress/report exceptions incorrectly. Half-precision conversion has two validation paths (`static_assert_extended_rounding!` and generic 8-bit immediate validation), so consistency with Intel semantics should be checked across chunks.

The constructor functions rely on lane ordering conventions. `_mm512_set*` and `_mm512_setr*` intentionally reverse or preserve argument order differently; regressions here tend to pass type checks while breaking ABI-level expectations.

Immediate rotate wrappers are layered on variable-rotate wrappers and set1 constructors defined elsewhere. Any mismatch in broadcast lane type, signed cast for 64-bit immediates, or variable-rotate helper semantics would affect every immediate rotate wrapper in this chunk.

## Unresolved Cross-Chunk References

- `_mm_cvtusepi64_epi32` starts before line 14626; only its final body line is visible here.
- The plain full-mask `_mm512_cvtusepi64_epi32`, `_mm256_cvtusepi64_epi32`, and related preceding conversion context are outside this chunk.
- `_mm512_set_epi32`, `_mm512_set_ps`, `_mm512_set_pd`, `_mm256_cvtph_ps`, `_mm_cvtph_ps`, and all set1 helpers used by this chunk are defined outside the visible range.
- Most backend intrinsics and vector wrapper methods are defined outside this chunk, including all `vcvt*`, `vgather*`, `vscatter*`, `vpcompress*`, `vexpand*`, `as_*x*`, and `simd_select_bitmask` definitions.
- The 64-bit right-rotate AVX-512VL group is split: `_mm256_ror_epi64` begins immediately after this chunk, and its mask/maskz plus 128-bit forms are not visible here.
- The safety contracts for raw-pointer gather/scatter/store APIs are documented only through local comments and Rust `unsafe`; any broader module-level safety policy must be reconciled with adjacent chunks.


### chunk_1e28b9499359_0005 lines 19936-25226

# Chunk Research: chunk_1e28b9499359_0005

Source: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512f.rs` lines 19936-25226.

## Scope

This chunk is a dense block of public x86 AVX-512 intrinsic wrappers. It continues a rotate-right immediate family at the beginning, then covers immediate and variable shifts, variable rotates, single-source permutes, variable-index permutes, two-source permutes, and the beginning of shuffle helpers. Most APIs are exposed as stable Rust intrinsics for `stdarch_x86_avx512` since 1.89, with `#[target_feature(enable = "avx512f")]` for 512-bit-only forms and `#[target_feature(enable = "avx512f,avx512vl")]` for 128-bit/256-bit forms.

## APIs Covered

### Rotate And Shift Families

- Lines 19936-20011 finish 64-bit immediate rotate-right wrappers for 256-bit and 128-bit vectors: `_mm256_ror_epi64`, `_mm256_mask_ror_epi64`, `_mm256_maskz_ror_epi64`, `_mm_ror_epi64`, `_mm_mask_ror_epi64`, and `_mm_maskz_ror_epi64`. These are `const fn` wrappers over the variable rotate-right helpers with the immediate splatted via `_mm256_set1_epi64x` or `_mm_set1_epi64x`.
- Lines 20025-20636 implement immediate logical shifts for 32-bit and 64-bit lanes: `_mm512_slli_epi32`, `_mm512_srli_epi32`, `_mm512_slli_epi64`, `_mm512_srli_epi64`, plus masked and zero-masked 512/256/128-bit variants. The 256-bit and 128-bit base unmasked forms are not defined in this slice; only their masked AVX-512VL wrappers are present.
- Lines 20655-21233 implement scalar-count logical and arithmetic shifts where `count` is passed as `__m128i`: `_mm512_sll_epi32`, `_mm512_srl_epi32`, `_mm512_sll_epi64`, `_mm512_srl_epi64`, `_mm512_sra_epi32`, `_mm512_sra_epi64`, and many mask/maskz variants for 512/256/128-bit widths. Some lower-width base helpers are cross-chunk dependencies.
- Lines 21249-21520 implement immediate arithmetic right shifts for 32-bit and 64-bit signed lanes: `_mm512_srai_epi32`, `_mm512_srai_epi64`, `_mm256_srai_epi64`, `_mm_srai_epi64`, and masked variants. The lower-width 32-bit unmasked `_mm256_srai_epi32` and `_mm_srai_epi32` are referenced but not defined here.
- Lines 21536-21789 implement per-lane variable arithmetic right shifts: `_mm512_srav_epi32`, `_mm512_srav_epi64`, `_mm256_srav_epi64`, `_mm_srav_epi64`, and mask/maskz variants. The 256/128-bit 32-bit base helpers are outside this chunk.
- Lines 21804-22384 implement per-lane rotate-left and rotate-right families for 32-bit and 64-bit lanes: `_mm*_rolv_epi32`, `_mm*_rorv_epi32`, `_mm*_rolv_epi64`, and `_mm*_rorv_epi64`, with mask and maskz forms.
- Lines 22399-22855 implement per-lane variable logical shifts: `_mm512_sllv_epi32`, `_mm512_srlv_epi32`, `_mm512_sllv_epi64`, `_mm512_srlv_epi64`, plus 512/256/128-bit mask and maskz variants. Lower-width unmasked base helpers are cross-chunk dependencies.

### Permute And Shuffle Families

- Lines 22870-23118 implement lane-local immediate permutes for floating-point elements: `_mm512_permute_ps`, `_mm512_permute_pd`, and 512/256/128-bit mask/maskz variants. Lower-width base permutes are referenced for masked AVX-512VL wrappers.
- Lines 23135-23376 implement immediate permutex forms for 64-bit integer and double lanes: `_mm512_permutex_epi64`, `_mm256_permutex_epi64`, `_mm512_permutex_pd`, `_mm256_permutex_pd`, plus mask/maskz wrappers.
- Lines 23391-23597 implement `permutevar` compatibility APIs for 512-bit integer, single, and double data, plus masked lower-width floating variants. These wrap explicit LLVM/arch intrinsics such as `vpermd`, `vpermilps`, and `vpermilpd`, or delegate to lower-width base helpers.
- Lines 23611-23929 implement `permutexvar` APIs for 32-bit and 64-bit integer, single, and double data. The 512-bit forms call `vpermd`, `vpermq`, `vpermps`, or `vpermpd`; the 256-bit `epi32` and `ps` forms delegate to AVX2-style `_mm256_permutevar8x32_*` helpers.
- Lines 23943-24630 implement two-source `permutex2var` APIs for 32-bit/64-bit integer, single, and double data across 512/256/128-bit widths. Each type family has unmasked, mask, maskz, and mask2 variants.
- Lines 24647-25224 implement the start of immediate shuffle APIs: `_mm512_shuffle_epi32` and masked 512/256/128 variants, `_mm512_shuffle_ps` and masked 512/256/128 variants, `_mm512_shuffle_pd` and masked 512/256/128 variants, `_mm512_shuffle_i32x4` and masked 512-bit variants, and `_mm256_shuffle_i32x4`. The chunk ends immediately before the documentation and implementation for `_mm256_mask_shuffle_i32x4`.

## Control Flow And Implementation Patterns

- Most functions are thin wrappers with a single unsafe block that converts public vector newtypes into portable SIMD lane vectors via `.as_*x*()`, computes the operation, then returns via `transmute(...)` or `.as_m*()`.
- Masked variants compute the full operation first, then use `simd_select_bitmask(k, computed, passthrough)`; writemask forms use `src` or, for `mask_permutex2var`, `a` as the passthrough. Zero-mask forms use the corresponding vector `ZERO`.
- Immediate logical shifts guard overshifts explicitly. For 32-bit lanes, `IMM8 >= 32` returns zero. For 64-bit lanes, `IMM8 >= 64` returns zero. Masked logical shifts use a zero computed vector in the overshift case before selecting with the source.
- Immediate arithmetic right shifts clamp the shift amount with `IMM8.min(31)` or `IMM8.min(63)` so overshifts preserve sign-fill semantics rather than zeroing.
- Per-lane logical variable shifts build a `no_overflow` mask by comparing count lanes against `u32::BITS` or `u64::BITS`; invalid counts are replaced with zero for the shift operation and then selected to zero in the final result.
- Per-lane arithmetic variable shifts also build `no_overflow`, but invalid counts are replaced with the maximum legal arithmetic shift count (`31` or `63`) to produce all sign bits.
- Variable rotates use `simd_funnel_shl` or `simd_funnel_shr` with the same vector as both funnel inputs, and mask the rotate count with `31` for 32-bit lanes or `63` for 64-bit lanes.
- Immediate permutes and shuffles use `simd_shuffle!` with explicit compile-time index arrays derived from `MASK`. Lane-local variants add offsets for each 128-bit or 256-bit lane. Two-input shuffles add the second vector's lane base offset when choosing from `b`.
- Two-source `permutex2var` mask2 variants are special: their passthrough value is the `idx` vector interpreted as the destination element type. Floating-point mask2 forms cast integer index vectors to float vectors before selection.

## State And Data

- No persistent state, globals, heap allocation, or mutation appears in this chunk.
- The important transient state is lane-typed SIMD values (`u32x16`, `i64x4`, `f32x8`, etc.), boolean/bitmask vectors such as `no_overflow`, computed operation results, and passthrough vectors used by mask selection.
- Public mask arguments are `__mmask16` for 16-lane 32-bit 512-bit operations and `__mmask8` for 8-lane 64-bit 512-bit operations and most 128/256-bit AVX-512VL forms.
- Const generic immediates are constrained with `static_assert_uimm_bits!`; most immediate controls require 8 bits, while some lower-width `permute_pd` forms require 4 or 2 bits.

## Dependencies

- Local vector wrapper types and mask types: `__m512i`, `__m256i`, `__m128i`, `__m512`, `__m256`, `__m128`, `__m512d`, `__m256d`, `__m128d`, `__mmask16`, and `__mmask8`.
- Portable SIMD lane types and helpers: `i32x16`, `u32x8`, `i64x2`, `f32x16`, `f64x8`, `simd_shl`, `simd_shr`, `simd_and`, `simd_lt`, `simd_select`, `simd_select_bitmask`, `simd_funnel_shl`, `simd_funnel_shr`, and `simd_shuffle!`.
- Architecture intrinsics used directly include `vpslld`, `vpsrld`, `vpsllq`, `vpsrlq`, `vpsrad`, `vpsraq` and width-suffixed variants, `vpermd`, `vpermq`, `vpermps`, `vpermpd`, `vpermilps`, `vpermilpd`, and the `vpermi2*` family.
- Lower-width or prior-chunk helpers referenced include `_mm256_sll_epi32`, `_mm_sll_epi32`, `_mm256_srl_epi32`, `_mm_srl_epi32`, `_mm256_sll_epi64`, `_mm_sll_epi64`, `_mm256_srl_epi64`, `_mm_srl_epi64`, `_mm256_sra_epi32`, `_mm_sra_epi32`, `_mm256_srav_epi32`, `_mm_srav_epi32`, `_mm256_sllv_epi32`, `_mm_sllv_epi32`, `_mm256_srlv_epi32`, `_mm_srlv_epi32`, `_mm256_sllv_epi64`, `_mm_sllv_epi64`, `_mm256_srlv_epi64`, `_mm_srlv_epi64`, lower-width `_mm*_permute_*`, `_mm*_shuffle_*`, and AVX2-style `_mm256_permutevar8x32_*`.
- Cross-type cast helpers used by floating mask2 forms include `_mm512_castsi512_ps`, `_mm256_castsi256_ps`, `_mm_castsi128_ps`, `_mm512_castsi512_pd`, `_mm256_castsi256_pd`, and `_mm_castsi128_pd`.

## Risks And Review Notes

- The code is highly repetitive, so copy/paste errors are the dominant risk: wrong lane width, wrong mask type, wrong passthrough vector, or wrong signedness can silently change semantics.
- Several `#[cfg_attr(test, assert_instr(...))]` comments note expected instruction-name mismatches, such as `vperm` where the intended mnemonic is `vpermq`, `vpermpd`, `vpermd`, `vpermi2*`, `vpermt2*`, or `vpshufd`. These appear intentional workarounds or test limitations, but they are worth preserving during refactors.
- The initial immediate rotate-right `epi64` wrappers have `assert_instr(vprolq, IMM8 = 15)` even though the public API is rotate-right. That may be due to immediate encoding equivalence, LLVM canonicalization, or a stale annotation; it should be verified before changing.
- Logical and arithmetic overshift handling differs by design. Logical immediate and variable shifts zero invalid counts; arithmetic shifts clamp to sign-propagating maximum counts. Any shared abstraction must preserve this distinction.
- Some mask2 `permutex2var` floating variants reinterpret `idx` bits as floating-point passthrough values. This is not a numeric conversion and should remain a bitcast-style operation.
- Many wrappers are `const fn` and carry `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`; direct calls to target intrinsics are not always const-compatible, so replacing portable SIMD implementations with architecture intrinsics could regress const evaluation.
- Public const generic ordering is controlled by `#[rustc_legacy_const_generics(...)]`; changing parameter order or indices would be an API compatibility hazard.

## Unresolved Cross-Chunk References

- The chunk starts in the middle of the immediate 64-bit rotate-right family. The likely `_mm512_ror_epi64` and its 512-bit masked variants are before line 19936.
- Many lower-width unmasked base helpers used by mask/maskz wrappers are defined outside this chunk, especially `_mm256_*` and `_mm_*` base forms for shifts, arithmetic shifts, variable shifts, permutes, and shuffles.
- The chunk ends at line 25226 in the documentation for `_mm256_mask_shuffle_i32x4`; its implementation and subsequent maskz/lower-width shuffle-i32x4 APIs continue in the next chunk.
- Instruction assertion comments mention known mismatches between LLVM emission and Intel mnemonic names. The authoritative test behavior and whether these comments are still current depend on surrounding test infrastructure outside this range.


### chunk_10f3d6f43d61_0006 lines 25227-30505

# Chunk Research: chunk_10f3d6f43d61_0006

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512f.rs`
Line range: 25227-30505

## Scope

This chunk is a large AVX-512F/AVX-512VL intrinsic wrapper section. It starts inside the documentation block for `_mm256_mask_shuffle_i32x4`, then defines complete intrinsic families for 128-bit-lane shuffles, extract/insert operations, duplicate-lane operations, unpack high/low operations, casts and zero-extension casts, scalar extraction, broadcasts, blends, align-right operations, integer bitwise operations, and the beginning of AVX-512 16-bit mask-register helpers.

All visible functions are Rust `pub const fn` or one `pub const unsafe fn`, mostly marked with `#[target_feature(enable = "avx512f")]` or `#[target_feature(enable = "avx512f,avx512vl")]`, stabilized under `stdarch_x86_avx512` since `1.89`, and many are const-unstable under `stdarch_const_x86`. The chunk ends at line 30505 in the doc comment for the next `_kortestc_mask16_u8` function; the last complete function in range is `_kortest_mask16_u8`.

## APIs

Major API families visible in this chunk:

- Shuffle wrappers: `_mm256_mask[z]_shuffle_i32x4`; `_mm512/_mm256_shuffle_i64x2` and masked variants; `_mm512/_mm256_shuffle_f32x4`; `_mm512/_mm256_shuffle_f64x2`.
- Extract wrappers: `_mm512/_mm256_extractf32x4_ps`, `_mm512_extracti64x4_epi64`, `_mm512_extractf64x4_pd`, `_mm512/_mm256_extracti32x4_epi32`, plus their mask and maskz forms.
- Duplicate wrappers: `_mm512_moveldup_ps`, `_mm512_movehdup_ps`, `_mm512_movedup_pd`, and 512/256/128-bit masked forms that delegate to existing lower-width SSE/AVX helpers where appropriate.
- Insert wrappers: `_mm512/_mm256_inserti32x4`, `_mm512_inserti64x4`, `_mm512/_mm256_insertf32x4`, `_mm512_insertf64x4`, plus mask and maskz variants.
- Unpack wrappers: high and low unpack families for `epi32`, `epi64`, `ps`, and `pd`, covering 512-bit base forms and 512/256/128-bit masked forms.
- Cast and zero-extension wrappers: `_mm512_castps*`, `_mm512_zextps*`, `_mm512_castpd*`, `_mm512_zextpd*`, `_mm512_castsi*`, `_mm512_zextsi*`, and bit reinterpret casts among `__m512`, `__m512d`, and `__m512i`.
- Scalar extraction: `_mm512_cvtsi512_si32`, `_mm512_cvtss_f32`, `_mm512_cvtsd_f64`.
- Broadcast wrappers: scalar and lane-group broadcasts for `d`, `q`, `ss`, `sd`, `i32x4`, `i64x4`, `f32x4`, and `f64x4`, with many masked forms.
- Blend wrappers: `_mm512/_mm256/_mm_mask_blend_{epi32,epi64,ps,pd}`.
- Align-right wrappers: `_mm512/_mm256/_mm_alignr_epi32` and `_mm512/_mm256/_mm_alignr_epi64`, with mask and maskz variants.
- Bitwise integer wrappers: `and`, `or`, `xor`, and `andnot` families over 32-bit lanes, 64-bit lanes, and full `si512` aliases.
- Mask-register helpers: `_cvtmask16_u32`, `_cvtu32_mask16`, `_kand_mask16`, `_mm512_kand`, `_kor_mask16`, `_mm512_kor`, `_kxor_mask16`, `_mm512_kxor`, `_knot_mask16`, `_mm512_knot`, `_kandn_mask16`, `_mm512_kandn`, `_kxnor_mask16`, `_mm512_kxnor`, and unsafe `_kortest_mask16_u8`.

Most APIs mirror Intel intrinsic names and documents. Masked wrappers consistently use `simd_select_bitmask(k, computed, src)` for writemasks and `simd_select_bitmask(k, computed, ZERO)` for zeromasks.

## Control Flow

The control flow is intentionally shallow and const-friendly:

- Immediate-controlled shuffles, extracts, inserts, and align-right functions validate const immediates with `static_assert_uimm_bits!`, then choose a compile-time `simd_shuffle!` pattern. Some use `match IMM & mask`; align-right functions first reduce the immediate with `%` and then match every possible lane shift.
- Non-masked base functions compute a vector result directly with `simd_shuffle!`, `simd_and`, `simd_or`, `simd_xor`, `simd_extract!`, or `transmute`.
- Mask functions call the corresponding base intrinsic when one exists, convert the result and fallback source to lane vectors with `.as_*x*()`, and select lanes through `simd_select_bitmask`.
- Some 256-bit and 128-bit masked functions rely on lower-width intrinsics defined elsewhere in the file, such as `_mm256_moveldup_ps`, `_mm_moveldup_ps`, `_mm256_unpackhi_epi32`, and `_mm_unpacklo_pd`.
- `andnot` is implemented compositionally as `and(xor(a, all_ones), b)`, using `_mm*_set1_epi32`, `_mm*_set1_epi64x` or related helpers, and the chunk's own bitwise helpers.
- `_kortest_mask16_u8` is the only complete unsafe function in the range. It ORs two masks, writes the "all ones" result to the caller-provided raw pointer, and returns whether the OR result is zero.

There are no loops, heap allocation, panics, or runtime dispatch tables in this chunk. The main branch points are immediate-value matches intended to lower to fixed SIMD instruction forms.

## State And Data Effects

- The vector intrinsics are pure value transformations. They do not mutate memory or global state.
- Writemask functions preserve lanes from `src` where the corresponding mask bit is unset; zeromask functions replace those lanes with typed zero vectors such as `i32x16::ZERO`, `i64x8::ZERO`, `f32x16::ZERO`, or `f64x8::ZERO`.
- Cast functions with "undefined" upper lanes intentionally use undefined-vector helpers such as `_mm_undefined_ps`, `_mm256_undefined_pd`, and `_mm_undefined_si128`; the documented semantics are valid but indeterminate upper bits, not uninitialized Rust memory.
- Zero-extension cast functions fill upper lanes using `_mm_set1_*` or `_mm*_setzero_*` helpers.
- `_kortest_mask16_u8` mutates exactly the memory pointed to by `all_ones` and has the usual raw-pointer safety dependency: the pointer must be valid and writable for `u8`.

## Dependencies

This chunk depends heavily on shared `core_arch` x86 SIMD infrastructure:

- Vector wrapper types and masks: `__m128`, `__m128d`, `__m128i`, `__m256`, `__m256d`, `__m256i`, `__m512`, `__m512d`, `__m512i`, `__mmask8`, and `__mmask16`.
- Internal SIMD vector aliases and constants: `i32x4`, `i32x8`, `i32x16`, `i64x2`, `i64x4`, `i64x8`, `f32x4`, `f32x8`, `f32x16`, `f64x2`, `f64x4`, and `f64x8`.
- Compiler intrinsics/macros: `simd_shuffle!`, `simd_select_bitmask`, `simd_and`, `simd_or`, `simd_xor`, `simd_extract!`, `transmute`, `static_assert_uimm_bits!`, and `unreachable_unchecked`.
- Neighbor intrinsics outside this chunk: lower-width base operations, cast helpers, undefined-vector helpers, zero/set helpers, and set1 helpers used by masks, inserts, broadcasts, and `andnot`.
- Test/codegen checking infrastructure through many `#[cfg_attr(test, assert_instr(...))]` annotations.

## Risks And Invariants

- Immediate widths are part of the API contract. Shuffle masks commonly assert 8 bits even when only some low bits are used, while extract/insert immediates assert 1 or 2 bits depending on lane count. Changing these assertions can break compatibility with Intel intrinsic behavior and const generic validation.
- Lane order is the central correctness invariant. Every `simd_shuffle!` index list encodes Intel lane semantics; a single wrong index silently changes vector behavior.
- The chunk contains many comments noting expected instruction mnemonics differ from generated or tested mnemonics, for example `vperm` instead of `vshufi64x2`, `vshuff64x2` instead of `vshuff32x4`, `vextractf32x4`/`vextractf64x4` where integer forms are expected, `vpalignr` instead of `valignd`/`valignq`, and generic `and`/`or`/`xor` for mask operations. These appear intentional in current tests but are fragile if LLVM codegen changes.
- Mask bit width must match the lane count used by `simd_select_bitmask`: 16-lane `i32`/`f32` operations use `__mmask16`, while 8-lane `i64`/`f64` operations use `__mmask8`. Several 128-bit functions still accept `__mmask8`, relying on only the low active lane bits.
- Cast helpers with indeterminate upper lanes must not be treated as zero-extension. This chunk provides separate `_zext*` functions for zeroed upper lanes.
- `unreachable_unchecked()` is safe only because the preceding modulo/mask reduces the immediate into the matched range. Rewriting those reductions would make the unchecked branch safety-sensitive.
- `_kortest_mask16_u8` writes through a raw pointer inside a `const unsafe fn`; callers must uphold pointer validity, and any wrapper must preserve the side effect and return-value convention.

## Unresolved Cross-Chunk References

- The opening documentation for `_mm256_mask_shuffle_i32x4` begins before line 25227, and its unmasked `_mm256_shuffle_i32x4` dependency is defined earlier.
- Many delegated lower-width base intrinsics are outside this range, including `_mm256_moveldup_ps`, `_mm_moveldup_ps`, `_mm256_movehdup_ps`, `_mm_movehdup_ps`, `_mm256_movedup_pd`, `_mm_movedup_pd`, `_mm256_unpack*`, `_mm_unpack*`, `_mm256_broadcast*`, and `_mm_broadcast*`.
- Helper constructors and undefined/zero vectors such as `_mm512_undefined_ps`, `_mm256_undefined_ps`, `_mm_set1_ps`, `_mm256_set1_pd`, `_mm512_setzero_si512`, `_mm_setzero_si128`, `_mm*_set1_epi32`, and `_mm*_set1_epi64x` or related helpers are defined outside this chunk.
- The chunk ends at line 30505 in the doc comment for `_kortestc_mask16_u8`; that function, `_kortestz_mask16_u8`, mask shift helpers, mask load/store helpers, and any following tests are in later chunks.
- Test modules or runtime validation for these intrinsics are not visible in this range, so behavioral coverage and codegen expectations can only be inferred from the inline `assert_instr` attributes.


### chunk_f40bb13673ea_0007 lines 30506-35614

# Chunk Research: chunk_f40bb13673ea_0007

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512f.rs`
Line range: 30506-35614

## Scope

This chunk is a large public-intrinsics section of the AVX-512F x86 core-arch implementation. It begins inside the documentation for `_kortestc_mask16_u8`, after the earlier `_kortest_mask16_u8` helper, and continues through mask operations, vector test operations, non-temporal memory operations, constructors and broadcasts, floating-point and integer comparisons, reductions, undefined-value helpers, unaligned 32-bit loads, and the first part of masked 32-bit-to-16/8-bit narrowing stores.

The range is mostly `pub` Rust intrinsic wrappers with `#[target_feature]`, `#[stable]`, `#[rustc_const_unstable]`, and `#[cfg_attr(test, assert_instr(...))]` metadata. Most functions are thin wrappers over portable SIMD operations, architecture-specific LLVM/codegen intrinsics, inline assembly, or helper intrinsics defined elsewhere in the same module.

## APIs Defined

Mask and `kortest` APIs:

- `_kortestc_mask16_u8`, `_kortestz_mask16_u8`, `_kshiftli_mask16`, `_kshiftri_mask16`, `_load_mask16`, `_store_mask16`.
- `_mm512_kmov`, `_mm512_int2mask`, `_mm512_mask2int`, `_mm512_kunpackb`, `_mm512_kortestc`, `_mm512_kortestz`.
- These operate on `__mmask16` values using plain integer operations, helper `_kor_mask16`, or raw pointer loads/stores.

Vector test APIs:

- `_mm512/_mm256/_mm_test_epi32_mask` and masked variants.
- `_mm512/_mm256/_mm_test_epi64_mask` and masked variants.
- `_mm512/_mm256/_mm_testn_epi32_mask` and masked variants.
- `_mm512/_mm256/_mm_testn_epi64_mask` and masked variants.
- The 512-bit forms require `avx512f`; 256-bit and 128-bit forms require `avx512f,avx512vl`.

Memory and constructor APIs:

- Non-temporal stores and load: `_mm512_stream_ps`, `_mm512_stream_pd`, `_mm512_stream_si512`, `_mm512_stream_load_si512`.
- Constructors and broadcasts: `_mm512_set_ps`, `_mm512_setr_ps`, `_mm512_set1_pd`, `_mm512_set1_ps`, `_mm512_set_epi32`, `_mm512_set1_epi8`, `_mm512_set1_epi16`, `_mm512_set1_epi32`, `_mm512_set1_epi64`, `_mm512_set4_epi64`, `_mm512_setr4_epi64`.
- Masked and zero-masked broadcasts exist for 32-bit and 64-bit integer elements at 512/256/128-bit widths.

Floating-point comparison APIs:

- Named 512-bit `ps`/`pd` wrappers for less-than, not-less-than, less-or-equal, not-less-or-equal, equal, not-equal, ordered, and unordered predicates.
- Generic immediate-controlled compare forms for 512/256/128-bit packed `ps` and `pd`.
- Round/SAE compare forms for 512-bit packed `ps`/`pd`.
- Scalar compare forms for low `ss` and `sd`, including round/SAE variants.
- These are non-`const fn` because they call backend compare intrinsics such as `vcmpps`, `vcmppd`, `vcmpss`, and `vcmpsd`.

Integer comparison APIs:

- Unsigned 32-bit, signed 32-bit, unsigned 64-bit, and signed 64-bit comparisons at 512/256/128-bit widths.
- For each family the chunk exposes named predicates for `<`, `>`, `<=`, `>=`, `==`, `!=`, plus generic immediate-controlled `_cmp_*_mask` and masked `_mask_cmp_*_mask` forms.
- Immediate-controlled integer compares use `_MM_CMPINT_ENUM` const generics and `static_assert_uimm_bits!(IMM3, 3)`.

Reduction, undefined, load, and conversion-store APIs:

- Integer and floating reductions for add, multiply, min, max, bitwise AND, and bitwise OR over 512-bit vectors, including masked variants.
- Undefined helpers `_mm512_undefined_pd`, `_mm512_undefined_ps`, `_mm512_undefined_epi32`, and `_mm512_undefined`, which return a valid zeroed value rather than uninitialized memory.
- Unaligned 32-bit loads `_mm512_loadu_epi32`, `_mm256_loadu_epi32`, and `_mm_loadu_epi32`.
- Masked narrowing stores from `i32` lanes to `i16` or `i8`: truncating, signed-saturating, and unsigned-saturating variants for 512/256/128-bit inputs. The chunk ends at the attributes for `_mm_mask_cvtsepi32_storeu_epi8`; its body is just outside the requested range.

## Control Flow

The functions are almost all straight-line wrappers. Named compare helpers forward to generic compare helpers with Intel predicate constants such as `_CMP_LT_OS`, `_CMP_NEQ_UQ`, `_CMP_ORD_Q`, and `_CMP_UNORD_Q`. Masked wrappers usually pass the input mask to a generic helper or combine a computed comparison result with `simd_select_bitmask`.

Vector test functions compute `a & b`, compare the result with an all-zero vector, and return the comparison bitmask. `test` uses nonzero checks; `testn` uses zero checks. Masked variants pass the writemask into the compare helper.

Generic integer comparison functions branch only through compile-time `match IMM3` dispatch. Cases map immediate values to equality, less-than, less-or-equal, false, not-equal, greater-or-equal, greater-than, and true/all-ones behavior. Masked generic forms build a vector mask from the writemask and AND the selected comparison with it.

Floating-point generic comparison functions validate immediate/SAE constants, convert Rust wrapper types to SIMD lane vectors, call the appropriate backend intrinsic, and cast the resulting signed mask to the public unsigned mask type.

Reduction functions either call `simd_reduce_*` directly or manually reduce floating vectors with shuffles and smaller-width SSE helpers. Masked reductions first replace inactive lanes with the operation identity: zero for add/or/max unsigned, one for multiply, min/max sentinels for min/max, and all-ones for bitwise AND.

Memory operations are direct side effects. Stream store/load wrappers use inline `asm!` with `vmovnt*` mnemonics. Unaligned loads use `ptr::read_unaligned`. Narrowing stores delegate to helper routines such as `vpmovdwmem*`, `vpmovsdwmem*`, `vpmovusdwmem*`, `vpmovdbmem*`, and `vpmovsdbmem*`.

## State And Data Effects

The pure mask, constructor, comparison, and reduction APIs do not mutate module state. They return scalar masks, scalar reductions, or vector wrapper values.

Unsafe memory functions have caller-visible state effects:

- `_load_mask16` and `_store_mask16` dereference raw mask pointers.
- `_mm512_stream_ps`, `_mm512_stream_pd`, and `_mm512_stream_si512` write 64 bytes using non-temporal stores and require the documented alignment constraints from their intrinsic contracts.
- `_mm512_stream_load_si512` reads a 64-byte SIMD value using a streaming load instruction.
- `_mm512/_mm256/_mm_loadu_epi32` read unaligned 64/32/16-byte vector payloads from `*const i32`.
- Masked narrowing stores write only active lanes selected by their `__mmask16` or `__mmask8` masks, through helper functions outside this chunk.

Const-evaluable wrappers are marked with `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]` when their implementation can be expressed through const-compatible integer/SIMD operations or raw pointer reads/writes. Floating comparison wrappers and inline-assembly memory operations are not const.

## Dependencies

Type and helper dependencies visible in this chunk include:

- Public architecture wrapper types and masks: `__m512`, `__m512d`, `__m512i`, `__m256`, `__m256d`, `__m256i`, `__m128`, `__m128d`, `__m128i`, `__mmask8`, and `__mmask16`.
- Portable SIMD vector aliases and methods: `i8x64`, `i16x32`, `i32x16`, `i64x8`, `u32x16`, `u64x8`, `f32x16`, `f64x8`, narrower `x8/x4/x2` variants, `ZERO`, `splat`, and wrapper conversion methods such as `as_i32x16`.
- SIMD operations and macros: `simd_eq`, `simd_ne`, `simd_lt`, `simd_le`, `simd_gt`, `simd_ge`, `simd_and`, `simd_bitmask`, `simd_select_bitmask`, `simd_reduce_add`, `simd_reduce_mul`, `simd_reduce_min`, `simd_reduce_max`, `simd_reduce_and`, `simd_reduce_or`, and `simd_shuffle!`.
- Immediate-validation macros: `static_assert_uimm_bits!` and `static_assert_mantissas_sae!`.
- Backend compare and conversion-store helpers: `vcmpps*`, `vcmppd*`, `vcmpss`, `vcmpsd`, and `vpmov*mem*` routines.
- Existing intrinsics from other parts of this module: `_mm512_and_epi32`, `_mm512_and_epi64`, `_mm256_and_si256`, `_mm_and_si128`, zero constructors, smaller-width min/max helpers, mask move helpers, and integer compare helpers reused by the vector test functions.
- Standard/core facilities: `transmute`, `mem::zeroed`, `ptr::read_unaligned`, and `crate::arch::asm!`.

The `#[target_feature]` annotations are part of the API contract. Several 128-bit and 256-bit AVX-512VL forms require both `avx512f` and `avx512vl`, while most 512-bit forms require only `avx512f`.

## Risks And Invariants

- This chunk starts and ends on source boundaries that are not complete semantic sections. The opening doc comment begins before line 30506, and the final visible lines are only attributes for a function whose signature/body are after line 35614.
- Intrinsic names, signatures, `target_feature` sets, const-generic ordering, and mask widths must match Intel/stdarch contracts. A mismatch can compile but expose the wrong ABI or runtime CPU-feature requirement.
- Const generic immediates are validated by macro assertions. Removing or weakening those checks would allow invalid compare predicates or SAE values to reach backend intrinsics.
- Masked operations rely on consistent lane-to-bit ordering in `simd_bitmask` and `simd_select_bitmask`. Any change in vector type or lane width can silently invert or shift mask semantics.
- Reduction masked variants rely on correct identity or sentinel fill values for inactive lanes. For example, min reductions use max sentinels, max reductions use min/zero sentinels, multiplication uses one, and bitwise AND uses all ones.
- Floating max/min reductions use scalar/vector helper semantics rather than `simd_reduce_max/min`; NaN and signed-zero behavior must remain compatible with the Intel intrinsic contract.
- Inline assembly memory operations and raw pointer reads/stores are unsafe. Alignment, validity, aliasing, and sufficient object size are caller obligations.
- Comments such as `should be vmovdqu32` and several `assert_instr(vcmp)` comments show places where generated instruction mnemonics may differ from the Intel mnemonic spelling while preserving behavior; instruction-assert tests may be sensitive to codegen changes.
- `_mm512_undefined*` functions intentionally return `mem::zeroed()` despite "undefined" naming. Treating them as true uninitialized values would be unsound in Rust.
- Several docs in the reduction area appear copy-pasted with inaccurate wording, such as masked min docs saying "by maximum" and one masked AND doc saying "by addition"; the implementations are more authoritative than the prose in this chunk.

## Unresolved Cross-Chunk References

- `_kortest_mask16_u8`, `_mm512_kxnor`, `_kor_mask16`, `_mm512_knot`, and `_mm512_kxor` are immediately before this range and establish part of the surrounding mask-operation section.
- The body of `_mm_mask_cvtsepi32_storeu_epi8` and subsequent unsigned-saturating 32-to-8 store variants begin after line 35614.
- Helper functions for narrowing stores (`vpmovdwmem*`, `vpmovsdwmem*`, `vpmovusdwmem*`, `vpmovdbmem*`, `vpmovsdbmem*`) are referenced but not defined in this chunk.
- The definitions/imports for SIMD vector aliases, wrapper types, predicate constants, compare backend intrinsics, assertion macros, `transmute`, `mem`, and `ptr` are outside this requested range.
- Several functions call intrinsics defined earlier or later in `avx512f.rs` or neighboring x86 modules, including zero constructors, bitwise AND helpers, mask move helpers, SSE min/max helpers, and compare helpers reused by vector tests.
- Test coverage and instruction assertions are only represented as attributes here; the actual test harness and `assert_instr` macro behavior are outside the chunk.


### chunk_ee7dc3c59400_0008 lines 35615-40576

# Chunk Research: chunk_ee7dc3c59400_0008

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512f.rs`
Line range: 35615-40576

## Scope

This chunk is a dense block of public x86/x86_64 AVX-512 intrinsic wrappers. It covers masked narrowing conversion stores, aligned and unaligned vector loads/stores, masked scalar loads/stores, masked expand-loads, constructors for `__m512d`, scalar masked arithmetic helpers, scalar approximate/math helpers, scalar rounding/scale helpers, fused multiply-add/subtract variants, and the beginning of scalar rounded arithmetic/max wrappers.

The code is almost entirely leaf wrappers around LLVM/x86 intrinsics, SIMD vector conversions, pointer reads/writes, and local macros. There is no persistent module state in this range.

## API Surface

### Masked narrowing conversion stores, lines 35615-35946

These `pub unsafe fn` wrappers convert wider integer vectors to narrower element widths and store only active lanes selected by a mask:

- `i32 -> i8`: `_mm_mask_cvtsepi32_storeu_epi8`, `_mm512_mask_cvtusepi32_storeu_epi8`, `_mm256_mask_cvtusepi32_storeu_epi8`, `_mm_mask_cvtusepi32_storeu_epi8`.
- `i64 -> i16`: `_mm512/_mm256/_mm_mask_cvtepi64_storeu_epi16`, signed-saturating `_cvtsepi64_storeu_epi16`, and unsigned-saturating `_cvtusepi64_storeu_epi16`.
- `i64 -> i8`: truncating `_cvtepi64_storeu_epi8`, signed-saturating `_cvtsepi64_storeu_epi8`, and unsigned-saturating `_cvtusepi64_storeu_epi8`.
- `i64 -> i32`: truncating `_cvtepi64_storeu_epi32`, signed-saturating `_cvtsepi64_storeu_epi32`, and unsigned-saturating `_cvtusepi64_storeu_epi32`.

They pass raw destination pointers to `vpmov*mem` helper intrinsics, using `mem_addr.cast()` where the helper takes a byte pointer but the public API is typed as `*mut i16` or `*mut i32`. The vector operand is converted with `as_i32x*()` or `as_i64x*()` before lowering.

### Basic load/store wrappers, lines 35957-36403

This section defines const-unstable unaligned and aligned memory operations:

- Unaligned integer stores and loads: `_mm512/_mm256/_mm_storeu_epi32`, `_mm512/_mm256/_mm_loadu_epi64`, `_mm512/_mm256/_mm_storeu_epi64`, `_mm512_loadu_si512`, `_mm512_storeu_si512`.
- Unaligned 512-bit floating loads/stores: `_mm512_loadu_pd`, `_mm512_storeu_pd`, `_mm512_loadu_ps`, `_mm512_storeu_ps`.
- Aligned 512-bit integer loads/stores: `_mm512_load_si512`, `_mm512_store_si512`.
- Aligned integer element aliases for 512/256/128-bit widths: `_mm512/_mm256/_mm_load_epi32`, `_mm512/_mm256/_mm_store_epi32`, `_mm512/_mm256/_mm_load_epi64`, `_mm512/_mm256/_mm_store_epi64`.
- Aligned 512-bit floating loads/stores: `_mm512_load_ps`, `_mm512_store_ps`, `_mm512_load_pd`, `_mm512_store_pd`.

All of these are `pub const unsafe fn` wrappers around `ptr::read`, `ptr::read_unaligned`, `ptr::write`, or `ptr::write_unaligned` after casting the typed pointer to the corresponding SIMD wrapper type. The aligned variants document required alignment and rely on caller safety.

### Masked vector loads, lines 36417-37167

This block exposes masked and zero-masked loads for 512, 256, and 128-bit vectors, both unaligned and aligned:

- Unaligned load families: `_mm512/_mm256/_mm_mask_loadu_epi32`, `_epi64`, `_ps`, `_pd` and corresponding `_maskz_` forms; 128-bit names use `_mm_mask_*`.
- Aligned load families: `_mm512/_mm256/_mm_mask_load_epi32`, `_epi64`, `_ps`, `_pd` and corresponding `_maskz_` forms; 128-bit names use `_mm_mask_*`.

The primary masked variants build an all-ones/all-zero vector mask with `simd_select_bitmask(k, splat(!0), ZERO)`, then call `simd_masked_load!` with `SimdAlign::Unaligned` or `SimdAlign::Vector`. The result vector is converted back with `as_m512i`, `as_m256i`, `as_m128i`, `as_m512`, `as_m256`, `as_m128`, `as_m512d`, `as_m256d`, or `as_m128d`.

The `_maskz_` forms are thin wrappers that call the masked form with the appropriate zero vector, such as `_mm512_setzero_si512`, `_mm256_setzero_si256`, `_mm_setzero_si128`, `_mm512_setzero_ps`, `_mm256_setzero_ps`, `_mm_setzero_ps`, `_mm512_setzero_pd`, `_mm256_setzero_pd`, or `_mm_setzero_pd`.

### Masked scalar loads/stores, lines 37181-37621

Scalar single/double masked loads and stores are implemented manually:

- Loads: `_mm_mask_load_ss`, `_mm_maskz_load_ss`, `_mm_mask_load_sd`, `_mm_maskz_load_sd`.
- Stores: `_mm_mask_store_ss`, `_mm_mask_store_sd`.

The scalar load wrappers construct the result with `simd_extract!`, raw pointer reads, and `simd_insert!`. They only read `mem_addr` if bit 0 of `k` is set. Masked forms preserve the upper lanes and use the source lower lane when inactive; zero-masked forms use zero for the lower lane when inactive. The scalar store wrappers only write when bit 0 of the mask is set, using `ptr::write`.

### Masked vector stores, lines 37268-37590

This section provides masked stores for 512, 256, and 128-bit vectors in unaligned and aligned forms:

- Unaligned store families: `_mm512/_mm256/_mm_mask_storeu_epi32`, `_epi64`, `_ps`, `_pd`; 128-bit forms use `_mm_mask_storeu_*`.
- Aligned store families: `_mm512/_mm256/_mm_mask_store_epi32`, `_epi64`, `_ps`, `_pd`; 128-bit forms use `_mm_mask_store_*`.

Each store constructs a vector lane mask with `simd_select_bitmask(mask, splat(!0), ZERO)` and delegates to `simd_masked_store!` with `SimdAlign::Unaligned` or `SimdAlign::Vector`. The vector argument is projected with `as_i32x*`, `as_i64x*`, `as_f32x*`, or `as_f64x*`.

### Masked expand-load wrappers, lines 37638-37927

This block exposes contiguous active-lane expand-load intrinsics:

- Integer: `_mm512/_mm256/_mm_mask_expandloadu_epi32`, `_epi64`, and 128-bit `_mm_mask_expandloadu_*`, plus `_maskz_` forms.
- Floating point: `_mm512/_mm256/_mm_mask_expandloadu_ps`, `_pd`, and 128-bit `_mm_mask_expandloadu_*`, plus `_maskz_` forms.

Masked variants call the corresponding `expandloadd_*`, `expandloadq_*`, `expandloadps_*`, or `expandloadpd_*` intrinsic and `transmute` the returned vector to the public SIMD wrapper. Zero-masked variants call the masked form with a zero vector.

### Set constructors, lines 37938-37976

`_mm512_setr_pd` builds an `f64x8` in argument order and transmutes it to `__m512d`. `_mm512_set_pd` provides the Intel-order constructor by reversing arguments and delegating to `_mm512_setr_pd`.

### Masked scalar move and arithmetic, lines 37982-38364

The following `pub const fn` wrappers implement masked scalar operations with explicit lane extraction/insertion:

- Move: `_mm_mask_move_ss`, `_mm_maskz_move_ss`, `_mm_mask_move_sd`, `_mm_maskz_move_sd`.
- Basic arithmetic: `_mm_mask/_maskz_add_ss`, `_add_sd`, `_sub_ss`, `_sub_sd`, `_mul_ss`, `_mul_sd`, `_div_ss`, `_div_sd`.

Only bit 0 of `__mmask8` affects these scalar operations. Masked forms initialize the lower result from `src`; zero-masked forms initialize the lower result to `0.0`; active lanes compute from the lower elements of `a` and `b`. Upper lanes are copied from `a` through `simd_insert!(a, 0, result)`.

### Scalar min/max/sqrt/approx/getexp/getmant/roundscale/scalef, lines 38383-39329

This region uses target intrinsics directly rather than manual scalar arithmetic:

- Min/max: `_mm_mask/_maskz_max_ss`, `_max_sd`, `_min_ss`, `_min_sd`.
- Square root: `_mm_mask/_maskz_sqrt_ss`, `_sqrt_sd`.
- Approximate reciprocal/sqrt: `_mm_rsqrt14_ss`, `_mm_mask/_maskz_rsqrt14_ss`, `_mm_rsqrt14_sd`, `_mm_mask/_maskz_rsqrt14_sd`, `_mm_rcp14_ss`, `_mm_mask/_maskz_rcp14_ss`, `_mm_rcp14_sd`, `_mm_mask/_maskz_rcp14_sd`.
- Exponent extraction: `_mm_getexp_ss`, `_mm_mask/_maskz_getexp_ss`, `_mm_getexp_sd`, `_mm_mask/_maskz_getexp_sd`.
- Mantissa normalization: `_mm_getmant_ss`, `_mm_mask/_maskz_getmant_ss`, `_mm_getmant_sd`, `_mm_mask/_maskz_getmant_sd`.
- Round-scale: `_mm_roundscale_ss`, `_mm_mask/_maskz_roundscale_ss`, `_mm_roundscale_sd`, `_mm_mask/_maskz_roundscale_sd`.
- Scale by exponent: `_mm_scalef_ss`, `_mm_mask/_maskz_scalef_ss`, `_mm_scalef_sd`, `_mm_mask/_maskz_scalef_sd`.

These wrappers convert public SIMD wrapper types to lane vectors, call `vmaxss`, `vmaxsd`, `vminss`, `vminsd`, `vsqrtss`, `vsqrtsd`, `vrsqrt14*`, `vrcp14*`, `vgetexp*`, `vgetmant*`, `vrndscale*`, or `vscalef*`, then `transmute` back where needed. Rounding-sensitive calls use `_MM_FROUND_CUR_DIRECTION` unless a const generic controls the immediate. `getmant` combines `SIGN << 2 | NORM` after validating immediate widths.

### Fused multiply-add/subtract scalar forms, lines 39349-39851

This section defines const implementations for scalar FMA-style masks:

- `fmadd`: `_mm_mask_fmadd_ss`, `_mm_maskz_fmadd_ss`, `_mm_mask3_fmadd_ss`, and double versions.
- `fmsub`: `_mm_mask_fmsub_ss`, `_mm_maskz_fmsub_ss`, `_mm_mask3_fmsub_ss`, and double versions.
- `fnmadd`: `_mm_mask_fnmadd_ss`, `_mm_maskz_fnmadd_ss`, `_mm_mask3_fnmadd_ss`, and double versions.
- `fnmsub`: `_mm_mask_fnmsub_ss`, `_mm_maskz_fnmsub_ss`, `_mm_mask3_fnmsub_ss`, and double versions.

Because these are `const fn`, they implement the scalar result manually with `simd_extract!`, sign negation, `fmaf32`/`fmaf64`, and `simd_insert!`. Mask semantics vary by Intel intrinsic form: regular `_mask_` forms generally preserve `a` in inactive lane 0, `_maskz_` forms use zero in inactive lane 0, and `_mask3_` forms preserve `c` in inactive lane 0 and copy upper lanes from `c`.

### Rounded scalar arithmetic and max start, lines 39868-40576

The final part of the chunk provides const-generic rounded scalar arithmetic:

- Add: `_mm_add_round_ss`, `_mm_mask/_maskz_add_round_ss`, `_mm_add_round_sd`, `_mm_mask/_maskz_add_round_sd`.
- Subtract: `_mm_sub_round_ss`, `_mm_mask/_maskz_sub_round_ss`, `_mm_sub_round_sd`, `_mm_mask/_maskz_sub_round_sd`.
- Multiply: `_mm_mul_round_ss`, `_mm_mask/_maskz_mul_round_ss`, `_mm_mul_round_sd`, `_mm_mask/_maskz_mul_round_sd`.
- Divide: `_mm_div_round_ss`, `_mm_mask/_maskz_div_round_ss`, `_mm_div_round_sd`, `_mm_mask/_maskz_div_round_sd`.
- Max begins with `_mm_max_round_ss`, `_mm_mask_max_round_ss`, `_mm_maskz_max_round_ss`, and the start of `_mm_max_round_sd`.

Every rounded arithmetic wrapper validates the const generic with `static_assert_rounding!(ROUNDING)`, then calls the matching `vaddss`, `vaddsd`, `vsubss`, `vsubsd`, `vmulss`, `vmulsd`, `vdivss`, or `vdivsd` intrinsic. The rounded max wrappers validate `SAE` with `static_assert_sae!(SAE)` and call `vmaxss` or `vmaxsd`. The `_maskz_` variants pass a zero vector source, while unmasked variants pass a zero vector and full scalar lane mask `0b1`.

## Control Flow

Control flow is intentionally simple and local:

- Most wrappers are single-call adapters that convert public SIMD wrapper types to internal lane vectors, call a lowering intrinsic or macro, then return or store.
- Masked vector loads/stores are branch-free at Rust source level; lane selection is encoded through `simd_select_bitmask` and `simd_masked_load!`/`simd_masked_store!`.
- Scalar masked load/store and const scalar arithmetic wrappers use a single `if (k & 0b00000001) != 0` branch, since only the low scalar lane is affected.
- Zero-masked wrappers often delegate to their masked counterparts with a zero vector, reducing duplicate control flow.
- Const-generic immediate wrappers validate immediates before lowering to target intrinsics.

## State and Safety Model

There is no owned mutable state or caching in this chunk. State is entirely in arguments and memory pointed to by raw pointers.

Safety obligations are pushed to callers for all `unsafe fn` and `const unsafe fn` APIs:

- Raw pointers must be valid for the element count and access type implied by the intrinsic.
- Store destinations must be writable for active masked lanes.
- Load sources must be readable for active masked lanes. For regular masked vector load intrinsics, hardware semantics determine whether inactive lanes suppress memory faults; the Rust wrapper delegates that behavior through masked load intrinsics/macros.
- Aligned load/store APIs require documented alignment: 64-byte for 512-bit operations, 32-byte for 256-bit operations, and 16-byte for 128-bit operations.
- `#[target_feature(enable = "avx512f")]` or `#[target_feature(enable = "avx512f,avx512vl")]` gates CPU feature requirements. The public API relies on callers using these functions only in valid target-feature contexts.

## Dependencies

Visible dependencies in this chunk include:

- SIMD wrapper types and masks: `__m512i`, `__m256i`, `__m128i`, `__m512`, `__m256`, `__m128`, `__m512d`, `__m256d`, `__m128d`, `__mmask8`, `__mmask16`.
- Internal vector types: `i32x16`, `i32x8`, `i32x4`, `i64x8`, `i64x4`, `i64x2`, `f32x16`, `f32x8`, `f32x4`, `f64x8`, `f64x4`, `f64x2`.
- Conversion methods such as `as_i32x16`, `as_i64x8`, `as_f32x4`, `as_m512i`, and related width/type variants.
- Pointer operations from `ptr`: `read`, `read_unaligned`, `write`, `write_unaligned`.
- Macros/helpers: `simd_select_bitmask`, `simd_masked_load!`, `simd_masked_store!`, `simd_extract!`, `simd_insert!`, `static_assert_uimm_bits!`, `static_assert_rounding!`, `static_assert_sae!`.
- Zero constructors: `_mm512_setzero_si512`, `_mm256_setzero_si256`, `_mm_setzero_si128`, `_mm512_setzero_ps`, `_mm256_setzero_ps`, `_mm_setzero_ps`, `_mm512_setzero_pd`, `_mm256_setzero_pd`, `_mm_setzero_pd`.
- Lowering intrinsics declared outside this chunk, including `vpmov*mem`, `expandload*`, `vadd*`, `vsub*`, `vmul*`, `vdiv*`, `vmax*`, `vmin*`, `vsqrt*`, `vrsqrt14*`, `vrcp14*`, `vgetexp*`, `vgetmant*`, `vrndscale*`, and `vscalef*`.
- `fmaf32` and `fmaf64` imported from `core::intrinsics` near the top of the file, used by the const FMA-style wrappers.
- Attribute/test infrastructure: `#[stable(...)]`, `#[rustc_const_unstable(...)]`, `#[rustc_legacy_const_generics(...)]`, and `#[cfg_attr(test, assert_instr(...))]`.

## Risks and Edge Cases

- Pointer alignment is a caller obligation for aligned APIs. The wrappers use plain `ptr::read`/`ptr::write` after casting to wide vector types; misuse can produce undefined behavior or hardware faults.
- Pointer casts for narrowing stores route `*mut i16`/`*mut i32` through helpers that accept `*mut i8`. Correctness depends on the external `vpmov*mem` declarations matching the expected byte-level memory layout.
- Mask width must match element count. Many 128-bit scalar or two-lane functions still accept `__mmask8`; only low bits are meaningful. For scalar functions, only bit 0 affects computation.
- The manual const scalar arithmetic wrappers use Rust scalar `+`, `-`, `*`, `/`, and `fmaf32`/`fmaf64`. These must continue to match Intel scalar intrinsic semantics for NaN, signed zero, exception, and rounding behavior in const contexts.
- Several `assert_instr` annotations include comments that the generated instruction should be a different mnemonic, for example aligned integer loads/stores asserting `vmovaps` while comments say `vmovdqa32`, `vmovdqa64`, or `vmovapd`. These are test-codegen risks rather than runtime behavior in this chunk.
- The chunk boundary cuts into `_mm_max_round_sd` at line 40573. Its body and following rounded max/min/sqrt/etc. APIs are not visible here, so this report cannot verify completion or symmetry of that family.

## Unresolved Cross-Chunk References

- The chunk starts in the middle of the preceding signed `i32 -> i8` narrowing store family. `_mm512_mask_cvtsepi32_storeu_epi8` and `_mm256_mask_cvtsepi32_storeu_epi8` are likely immediately before line 35615 but are outside this chunk.
- All `vpmov*mem` helper declarations are outside this chunk, found later in the file in the target intrinsic declaration area. Their signatures and exact LLVM mapping must be validated there.
- The `expandload*` helper declarations are outside this chunk, also later in the file. This chunk only shows their use.
- The definitions of `simd_masked_load!`, `simd_masked_store!`, `simd_select_bitmask`, `simd_extract!`, `simd_insert!`, `static_assert_rounding!`, `static_assert_sae!`, and `static_assert_uimm_bits!` are outside this chunk.
- Type definitions and conversion methods for `__m*` wrappers and lane-vector types are outside this chunk.
- The rounded max family continues beyond line 40576. The final implementation of `_mm_max_round_sd` and any subsequent rounded max/min APIs must be covered by the next chunk.


### chunk_dc6bd4cd9775_0009 lines 40577-45933

# Chunk Research: chunk_dc6bd4cd9775_0009

Source: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512f.rs`, lines 40577-45933.

## Scope

This chunk covers the tail of a scalar AVX-512 max wrapper, a long set of public AVX-512F scalar floating-point wrappers with rounding, SAE, masking, conversion, fixup, FMA, comparison, and immediate-control APIs, the public constants for comparison/mantissa/permutation enums, the latter part of the module's LLVM intrinsic declaration block, and the beginning of the `#[cfg(test)]` test module. The line range starts mid-function at line 40577 and ends inside the test module, so both boundaries depend on adjacent chunks.

## APIs

The public APIs in this chunk are all stable under `#[stable(feature = "stdarch_x86_avx512", since = "1.89")]` and generally require `#[target_feature(enable = "avx512f")]`.

- Lines 40592-40743 expose masked and maskz scalar max/min wrappers for lower `sd`/`ss` lanes: `_mm_mask_max_round_sd`, `_mm_maskz_max_round_sd`, `_mm_min_round_ss`, `_mm_mask_min_round_ss`, `_mm_maskz_min_round_ss`, `_mm_min_round_sd`, `_mm_mask_min_round_sd`, `_mm_maskz_min_round_sd`.
- Lines 40768-40888 expose scalar square-root wrappers with explicit `ROUNDING`: `_mm_sqrt_round_ss`, `_mm_mask_sqrt_round_ss`, `_mm_maskz_sqrt_round_ss`, and `sd` equivalents.
- Lines 40908-41015 expose scalar exponent extraction wrappers with `SAE`: `_mm_getexp_round_ss`, `_mm_mask_getexp_round_ss`, `_mm_maskz_getexp_round_ss`, and `sd` equivalents.
- Lines 41043-41235 expose scalar mantissa normalization wrappers parameterized by `NORM`, `SIGN`, and `SAE`: `_mm_getmant_round_ss`, `_mm_mask_getmant_round_ss`, `_mm_maskz_getmant_round_ss`, and `sd` equivalents.
- Lines 41270-41416 expose scalar roundscale wrappers parameterized by `IMM8` and `SAE` for `ss` and `sd`, including mask and maskz forms.
- Lines 41446-41582 expose scalar `scalef` wrappers parameterized by `ROUNDING` for `ss` and `sd`, including mask and maskz forms.
- Lines 41611-42616 expose scalar rounded fused multiply-add/subtract families for `ss` and `sd`: `_mm_fmadd_round_*`, `_mm_fmsub_round_*`, `_mm_fnmadd_round_*`, `_mm_fnmsub_round_*`, plus `_mask`, `_maskz`, and `_mask3` variants.
- Lines 42644-42929 expose `_mm_fixupimm_*` and `_mm_fixupimm_round_*` wrappers for `ss` and `sd`, including mask and maskz forms, parameterized by `IMM8` and optionally `SAE`.
- Lines 42955-43155 expose masked scalar float conversion wrappers between `ss` and `sd`, including rounding/SAE forms: `_mm_mask_cvtss_sd`, `_mm_maskz_cvtss_sd`, `_mm_mask_cvtsd_ss`, `_mm_maskz_cvtsd_ss`, `_mm_cvt_roundss_sd`, `_mm_mask_cvt_roundss_sd`, `_mm_maskz_cvt_roundss_sd`, `_mm_cvt_roundsd_ss`, `_mm_mask_cvt_roundsd_ss`, `_mm_maskz_cvt_roundsd_ss`.
- Lines 43179-43584 expose scalar float-to-`i32`/`u32` conversion and truncating conversion wrappers, with aliases such as `_mm_cvt_roundss_si32` and `_mm_cvt_roundss_i32`, plus default-rounding forms like `_mm_cvtss_i32`, `_mm_cvttss_i32`, `_mm_cvtsd_i32`, and unsigned variants.
- Lines 43356-43611 expose integer-to-scalar-float conversion wrappers. The rounded signed/unsigned single-precision forms call LLVM intrinsics, while `_mm_cvti32_ss`, `_mm_cvti32_sd`, `_mm_cvtu32_ss`, and `_mm_cvtu32_sd` are `pub const fn` wrappers using Rust casts and `simd_insert!`.
- Lines 43627-43646 expose `_mm_comi_round_ss` and `_mm_comi_round_sd`, parameterized by comparison immediate `IMM5` and `SAE`.
- Lines 43658-43702 define public comparison and mantissa-control constants: `_MM_CMPINT_*`, `_MM_MANT_NORM_*`, and `_MM_MANT_SIGN_*`.
- Lines 43705-44354 define the `_MM_PERM_*` public constants, enumerating all four-symbol lane-selection immediates from `AAAA` through `DDDD` with values `0x00` through `0xFF`.
- Lines 44362-45051 are `extern "C"` declarations for LLVM x86 AVX-512 intrinsics. This segment includes reciprocal/rsqrt, vector float/int conversions, half conversions, narrowing moves and narrowing stores, gather/scatter, compare, shifts, permutations, compress/expand, scalar rounded arithmetic, scalar min/max/sqrt/getexp/getmant, scalar reciprocal/rsqrt, roundscale/scalef, scalar rounded FMA, fixupimm, scalar conversion, `vcomi`, and expand-load intrinsic symbols.
- Lines 45056-45933 start `mod tests` and include tests for earlier public APIs: abs, masked move, add, sub, and multiply families for `m512`, `m256`, and `m128` forms. These tests are not primarily for the public APIs introduced earlier in this exact chunk, but they share the module's test infrastructure.

## Control Flow

Most wrappers follow a mechanical control-flow pattern:

1. Enter a safe public intrinsic wrapper marked `#[target_feature(enable = "avx512f")]`.
2. Validate const-generic immediate operands with macros such as `static_assert_sae!`, `static_assert_rounding!`, `static_assert_mantissas_sae!`, or `static_assert_uimm_bits!`.
3. Convert public SIMD wrapper types to compiler vector types with methods such as `as_f32x4()` and `as_f64x2()`.
4. Call a private `extern "C"` LLVM intrinsic declaration.
5. Convert the compiler vector result back to the public type with `transmute`, or insert a scalar lane with `simd_insert!`.

Mask control is consistently lane-0 oriented for scalar `ss`/`sd` operations. Unmasked forms typically use `0b1` or `0b11111111` masks with a zero source vector. Masked forms pass a caller-supplied `src` vector and mask `k`. Maskz forms pass a zero source vector and mask `k`, producing zero when the low mask bit is clear. For scalar operations, upper lanes are intentionally preserved from the documented source operand (`a`, `src`, or `c` depending on intrinsic form).

The FMA families are the main deviation from direct vector intrinsic calls. They extract lane 0 from input vectors with `simd_extract!`, manipulate signs for `fmsub`, `fnmadd`, and `fnmsub`, call `vfmaddssround` or `vfmaddsdround`, and insert the result into the appropriate destination vector. Mask variants branch on `(k & 0b00000001) != 0`; when the bit is clear, `_mask` variants preserve the current low lane of `a`, `_maskz` variants use `0.`, and `_mask3` variants preserve the low lane of `c`.

The conversion wrappers split into several patterns. Float-to-int and truncating forms directly call `vcvt*` or `vcvtt*` LLVM intrinsics with either a const rounding/SAE value or `_MM_FROUND_CUR_DIRECTION`. Rounded integer-to-float single-precision forms call LLVM intrinsics. The non-rounded const forms for signed/unsigned integer insertion use Rust scalar casts to `f32`/`f64` followed by `simd_insert!`.

The test section uses `#[simd_test(enable = "...")]` functions. Each test constructs vectors with `_mm*_set*` helpers, calls the intrinsic under test, and compares with `assert_eq_m512`, `assert_eq_m512i`, `assert_eq_m256`, `assert_eq_m256i`, `assert_eq_m128`, or `assert_eq_m128i`.

## State and Data

There is no mutable module-level state in this chunk. State is limited to local variables inside wrappers and test functions.

Important local data conventions:

- `src` is the merge value for writemask forms.
- `k` is an AVX-512 mask (`__mmask8` in these scalar APIs); only low bit 0 affects scalar low-lane results.
- Zero-mask forms use typed zero vectors such as `f32x4::ZERO`, `f64x2::ZERO`, `_mm_setzero_ps()`, and `_mm_setzero_pd()`.
- `IMM8`, `IMM5`, `NORM`, `SIGN`, `SAE`, and `ROUNDING` are const-generic immediate operands checked before intrinsic calls.
- Mantissa control combines `SIGN` and `NORM` as `SIGN << 2 | NORM`.
- FMA local variables (`fmadd`, `fmsub`, `fnmadd`, `fnmsub`) model lane-0 state before reinsertion.

The public constants define immediate values used by other wrappers and callers:

- `_MM_CMPINT_*` maps comparison predicates to `0x00..0x07`.
- `_MM_MANT_NORM_*` and `_MM_MANT_SIGN_*` map mantissa interval/sign policy values.
- `_MM_PERM_*` maps every 4-lane A/B/C/D permutation selector to its 8-bit immediate value.

## Dependencies

This chunk depends on definitions and macros outside the visible range:

- Public SIMD types and masks: `__m128`, `__m128d`, `__m128i`, `__mmask8`, and the wider test types.
- Compiler vector aliases and constants: `f32x4`, `f64x2`, `i32x4`, `i64x2`, `f32x16`, `f64x8`, and related vector types used by `extern` declarations.
- Utility macros and functions: `static_assert_sae!`, `static_assert_rounding!`, `static_assert_mantissas_sae!`, `static_assert_uimm_bits!`, `simd_extract!`, `simd_insert!`, `transmute`, `_mm_setzero_ps`, `_mm_setzero_pd`.
- Const type aliases or enum aliases: `_MM_MANTISSA_NORM_ENUM`, `_MM_MANTISSA_SIGN_ENUM`, `_MM_PERM_ENUM`, `_MM_CMPINT_ENUM`.
- Rounding constants such as `_MM_FROUND_CUR_DIRECTION` and `_MM_FROUND_NO_EXC`.
- LLVM x86 intrinsic symbols named by `#[link_name = "..."]`; Rust wrapper correctness depends on these signatures exactly matching LLVM's expected vector widths, mask widths, and immediate operands.
- Test dependencies: `stdarch_test::simd_test`, `crate::core_arch::assert_eq_const`, `crate::core_arch::x86::*`, `crate::hint::black_box`, `crate::mem`, and assertion helpers from other parts of the file.

## Risks and Edge Cases

- The line range begins mid-wrapper. The preceding chunk owns the start of the unmasked `_mm_max_round_sd` implementation, but this chunk sees its closing body and therefore depends on that boundary for complete API accounting.
- Most wrappers are safe functions that contain `unsafe` implementation blocks. Soundness relies on the `#[target_feature]` call contract, correct LLVM intrinsic signatures, and faithful bitcasting between public SIMD types and internal vector types.
- Const-immediate validation is critical. Missing or overly broad `static_assert_*` checks could allow invalid immediates that LLVM expects to be compile-time constants in a narrow range.
- Scalar mask handling uses only bit 0. Incorrect mask constants such as `0b11111111` still behave as intended for low-lane operations, but the distinction between `0b1` and all-lane masks can obscure scalar intent.
- FMA wrappers manually emulate subtraction and negated multiplication by sign-flipping scalar operands before calling rounded fused multiply-add. This concentrates semantic risk in the sign manipulation and in preserving the documented upper-lane source for `_mask`, `_maskz`, and `_mask3` variants.
- The `_mm_comi_round_ss` and `_mm_comi_round_sd` attributes include comments saying the asserted instruction should be `vcomiss`/`vcomisd` while the current `assert_instr` uses `vcmp`. This is an explicit local test/encoding concern visible in the chunk.
- The `pub const fn` integer-to-float insertion wrappers use Rust casts rather than the LLVM rounded conversion intrinsics. That is intentional for non-rounding forms but is a semantic distinction from the rounded wrappers.
- The very large `_MM_PERM_*` constant table is repetitive and vulnerable to copy/paste errors. The sequence appears systematic, but this chunk alone does not show type alias definitions or generation provenance.
- The `extern "C"` block contains many declarations not used by the public wrappers in this exact line range. Their correctness may be exercised by wrappers from earlier or later chunks, so unused-in-chunk declarations still carry cross-chunk risk.
- Test coverage visible at the end starts at basic abs/move/add/sub/mul tests and does not yet cover the scalar round/min/max/getexp/getmant/FMA/conversion APIs introduced earlier in this chunk. Relevant tests may be in later lines beyond this chunk.

## Unresolved Cross-Chunk References

- The function body fragment at lines 40577-40582 belongs to a public wrapper whose signature and documentation start before this chunk.
- Type aliases for `_MM_CMPINT_ENUM`, `_MM_MANTISSA_NORM_ENUM`, `_MM_MANTISSA_SIGN_ENUM`, and `_MM_PERM_ENUM` are referenced but not defined in this chunk.
- The definitions of the static assertion macros, vector aliases, SIMD public types, mask types, `simd_extract!`, `simd_insert!`, and assertion helpers are outside this chunk.
- The start of the `extern "C"` intrinsic declaration block is before line 44362, so this chunk only sees a suffix of the private intrinsic ABI surface.
- The `mod tests` section continues after line 45933, so the visible tests are only the beginning of the full AVX-512F test suite.


### chunk_c61af738cd96_0010 lines 45934-52877

# Chunk Research: chunk_c61af738cd96_0010

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512f.rs`
Line range: 45934-52877

## Scope

This chunk is inside the `avx512f.rs` SIMD test area for x86/x86_64 AVX-512F intrinsics. It does not define public intrinsic APIs; instead it validates already-defined APIs using `#[simd_test(enable = "...")]` test functions, mostly with fixed vectors, masks, immediate const generics, and architecture feature gates.

The range starts in the body of the preceding `_mm512_maskz_mul_ps` test and then covers tests for single-precision arithmetic, min/max, square root, fused multiply-add/subtract variants, approximate reciprocal operations, exponent/mantissa helpers, rounding-mode variants, conversions, gathers/scatters, comparison-mask operations, vector constructors, zero constructors, and the start of unaligned load/store tests. It ends inside `test_mm512_loadu_ps`; that test's assertion continues after the requested range.

## APIs Exercised

Visible intrinsic families include:

- Masked single-precision arithmetic: `_mm512_div_ps`, `_mm512_mask_div_ps`, `_mm512_maskz_div_ps`, and 256-bit/128-bit `avx512vl` variants for masked `mul`/`div`.
- Integer and float min/max: signed and unsigned `_mm512_{max,min}_epi32`, `_mm512_{max,min}_epu32`, `_mm512_{max,min}_ps`, plus masked/maskz 512/256/128 variants.
- Square root and reciprocal estimates: `_mm512_sqrt_ps`, `_mm*_mask{,z}_sqrt_ps`, `_mm*_rcp14_ps`, and `_mm*_rsqrt14_ps`.
- FMA variants: `_mm512_fmadd_ps`, `_mm512_fmsub_ps`, `_mm512_fmaddsub_ps`, `_mm512_fmsubadd_ps`, `_mm512_fnmadd_ps`, `_mm512_fnmsub_ps`, plus `mask`, `maskz`, and `mask3` forms and 256/128-bit `avx512vl` forms.
- Exponent/mantissa and scaling helpers: `_mm*_getexp_ps`, `_mm*_getmant_ps`, `_mm*_roundscale_ps`, `_mm*_scalef_ps`, `_mm*_fixupimm_ps`, and their masked forms.
- Ternary logic: `_mm512_ternarylogic_epi32`, `_mm256_ternarylogic_epi32`, `_mm_ternarylogic_epi32`, and masked/maskz forms using immediate truth tables.
- Rounding-control variants: 512-bit-only tests for `_mm512_*_round_ps`, including add/sub/mul/div/sqrt, FMA families, max/min, getexp, roundscale, scalef, fixupimm, getmant, and conversion variants using `_MM_FROUND_*` constants.
- Conversion APIs: float-to-int and int-to-float conversions, signed/unsigned widening and narrowing conversions, saturating signed/unsigned narrowing (`cvtsepi32`, `cvtusepi32`), truncating conversions (`cvtt*`), and half-precision pack/unpack conversion families (`cvtps_ph`, `cvtph_ps`, and round variants).
- Memory APIs: unsafe `_mm512_i32gather_ps`, `_mm512_mask_i32gather_ps`, `_mm512_i32gather_epi32`, `_mm512_mask_i32gather_epi32`, `_mm512_i32scatter_ps`, `_mm512_mask_i32scatter_ps`, `_mm512_i32scatter_epi32`, `_mm512_mask_i32scatter_epi32`, `_mm512_loadu_pd`, `_mm512_storeu_pd`, and the start of `_mm512_loadu_ps`.
- Comparison-mask APIs: ordered/unordered and predicate-based float comparisons for `ps`, scalar `ss`, scalar `sd`, plus signed and unsigned epi32/epu32 comparison masks and generic immediate comparison forms.
- Constructors and zero helpers: `_mm512_set_epi8`, `_mm512_set_epi16`, `_mm512_set_epi32`, `_mm512_setr_epi32`, `_mm512_set1_epi8`, `_mm512_set1_epi16`, `_mm512_set1_epi32`, `_mm512_set_ps`, `_mm512_setr_ps`, `_mm512_set1_ps`, `_mm512_set4_epi32`, `_mm512_set4_ps`, `_mm512_setr4_epi32`, `_mm512_setr4_ps`, `_mm512_setzero_si512`, `_mm512_setzero_epi32`, `_mm512_setzero_ps`, and `_mm512_setzero`.

Most APIs are exercised in three mask styles where applicable:

- plain operation, usually for 512-bit AVX-512F only;
- merge-masked form preserving a source vector in inactive lanes;
- zero-masked form zeroing inactive lanes;
- `mask3` FMA-style form, where inactive lanes come from the third arithmetic operand.

## Control Flow

Control flow is flat test code:

1. Each `#[simd_test]` function constructs one or more vector operands with `_mm*_set*` helpers.
2. It calls a target intrinsic, often first with a zero mask to validate merge/zero inactive-lane behavior, then with a full or partial mask to validate active-lane behavior.
3. It constructs expected vectors or scalar masks.
4. It asserts equality through helper assertions such as `assert_eq_m512`, `assert_eq_m512i`, `assert_eq_m512d`, `assert_eq_m256`, `assert_eq_m256i`, `assert_eq_m128`, `assert_eq_m128i`, or plain `assert_eq!`.

There are no loops except in scatter tests, where small `for` loops build expected arrays after the unsafe scatter writes. There are no public branches or dispatch paths in this chunk; test dispatch is handled by the `simd_test` harness and feature gating.

Unsafe blocks are limited to pointer-based gather/scatter/load/store intrinsics. They use local arrays and in-bounds index vectors with scale immediate `<4>` for word addressing.

## State

The chunk maintains only local test state:

- Vector values: local `a`, `b`, `c`, `src`, `r`, and `e` variables hold input, source, result, and expected SIMD values.
- Mask values: literal masks such as `0`, `0b00000000_11111111`, `0b11111111_00000000`, `0b10101010_10101010`, and `0b01111010_01111010` model lane activation and returned comparison masks.
- Immediate operands: const generic immediate arguments model rounding modes, mantissa controls, fixup controls, ternary-logic truth tables, comparison predicates, and gather/scatter scale factors.
- Memory state: gather tests read from local arrays created by `core::array::from_fn`; scatter tests mutate local arrays and compare them to constructed expected arrays.
- Floating-point edge state: tests intentionally include `f32::MAX`, `f32::MIN`, `f32::NAN`, infinities from overflow/divide-by-zero, tiny values sensitive to rounding, and half-precision payload constants encoded through integer vectors.

There is no persistent module-level state visible in this range.

## Dependencies

This chunk depends on definitions outside the requested line range:

- The surrounding `tests` module, imports, target gating, and helper assertion functions are defined earlier in `avx512f.rs` or shared test support.
- All tested intrinsics and constants are defined earlier in `avx512f.rs` or related x86 modules: vector types like `__m512`, `__m512i`, `__m512d`, constants such as `_MM_FROUND_NO_EXC`, `_MM_FROUND_CUR_DIRECTION`, `_CMP_LT_OQ`, `_CMP_GE_OS`, `_MM_CMPINT_LT`, `_MM_MANT_NORM_*`, and `_MM_MANT_SIGN_*`.
- `#[simd_test(enable = "avx512f")]` and `#[simd_test(enable = "avx512f,avx512vl")]` require the test harness to compile and run each function only with the requested CPU features.
- `black_box` is used in the unaligned load tests to keep pointer loads from being optimized away.
- The chunk assumes Rust's const-eval support for many `const fn` tests and const generic immediates; non-const tests are used where floating-point behavior or unsafe memory operations are involved.

## Risks

- The range starts mid-test and ends mid-test, so local review cannot fully validate the first `_mm512_maskz_mul_ps` test or the final `_mm512_loadu_ps` test without adjacent chunks.
- A visible likely test bug appears in `test_mm_maskz_max_ps`: after validating `_mm_maskz_max_ps(0, ...)`, the nonzero-mask path calls `_mm_mask_max_ps(...)` rather than `_mm_maskz_max_ps(...)`. That means the active-lane behavior is covered, but the nonzero zero-masked API path is not directly exercised there.
- Many expected values encode lane order through `_mm*_set_ps` versus `_mm*_setr_ps`. These helpers intentionally reverse or preserve order, so an incorrect choice can make a test pass or fail for lane-order reasons rather than intrinsic semantics.
- Several unsigned conversion tests compare results through signed `i32`/`i8` representations, using values like `-1` for all-ones unsigned outputs. This is normal for SIMD integer bit patterns but can obscure whether a result is a saturating value, an invalid-conversion all-ones value, or a signed value.
- Rounding tests assert exact `f32` bit-level results for tiny values and mode-dependent arithmetic. They are valuable for regressions but sensitive to backend lowering, immediate handling, and exception-suppression controls.
- Half-precision tests use large integer literals such as `4323521613979991040` as packed half payloads. These are compact but opaque; a wrong payload would be hard to audit without decoding the half lanes.
- Some binary mask literals have unusual grouping or leading zeros, for example `0b000001010_00001010` and `0b01100000_0110000`. They may be numerically intentional, but their formatting is easy to misread during maintenance.
- Unsafe gather/scatter/load/store tests rely on valid local pointers and in-bounds scaled indexes. The current indexes are bounded by 256-element arrays, but future edits to scale or index vectors could introduce undefined behavior in tests.

## Unresolved Cross-Chunk References

- Lines before 45934 contain the start of `test_mm512_maskz_mul_ps` and likely the preceding multiplication test family; this chunk only sees its tail.
- Earlier parts of `avx512f.rs` define the public intrinsics being tested, including the macro or intrinsic lowering patterns that this chunk validates.
- Earlier test-support code defines `simd_test`, `assert_eq_m*` helpers, `black_box`, and any architecture-specific test setup.
- Lines after 52877 complete `test_mm512_loadu_ps` and continue the memory-load/store test sequence. The final assertion for `_mm512_loadu_ps` is outside this chunk.
- Adjacent chunks are needed to determine whether the comparison-mask and constructor test families continue into double-precision or integer-width variants beyond the visible line range.


### chunk_3d5a05ceab67_0011 lines 52878-60125

# Chunk Research: chunk_3d5a05ceab67_0011

Source: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512f.rs`
Line range: 52878-60125

## Scope

This chunk is inside the `#[cfg(test)] mod tests` module for Rust `core_arch` x86 AVX-512F intrinsics. It contains test cases only; it does not define public intrinsics, types, target-feature wrappers, or LLVM intrinsic bindings. The chunk covers 611 `test_*` functions, with 322 gated by `#[simd_test(enable = "avx512f")]` and 289 gated by `#[simd_test(enable = "avx512f,avx512vl")]`.

The visible API surface is therefore the AVX-512F and AVX-512VL intrinsic test coverage exercised through imported `crate::core_arch::x86::*` functions, not production API definitions. Most tests construct vectors with `_mm*_set*` helpers, call one intrinsic under test, and compare against expected vectors or masks with `assert_eq_m*` helpers or scalar `assert_eq!`.

## Covered Intrinsic Families

### Masked loads and stores

The first full section tests unaligned and aligned load/store variants for 512-bit, 256-bit, and 128-bit integer and floating vectors:

- `_mm512_storeu_ps`, `_mm512_mask_load[u]_{epi32,epi64,ps,pd}`, `_mm512_maskz_load[u]_*`, `_mm512_mask_store[u]_*`.
- AVX-512VL forms such as `_mm256_mask_loadu_epi32`, `_mm256_maskz_load_pd`, `_mm_mask_storeu_ps`, and related aligned forms.
- Scalar masked load/store for `ss` and `sd`, including `_mm_mask_load_ss`, `_mm_maskz_load_sd`, `_mm_mask_store_ss`, and `_mm_mask_store_sd`.

These tests use `black_box` for load pointers, explicit `#[repr(align(...))]` structs for aligned accesses, and arrays initialized with sentinel values to verify masked lanes preserve source or memory contents.

### Vector construction, shifts, rotates, and permutations

The chunk tests vector construction and lane movement:

- `_mm512_setr_pd`, `_mm512_set_pd`, masked `_mm*_set1_epi32`.
- Immediate and variable rotates/shifts for 32-bit lanes: `rol`, `ror`, `slli`, `srli`, `rolv`, `rorv`, `sllv`, `srlv`, `sll`, `srl`, `sra`, `srav`, and `srai`, including masked and mask-zero forms.
- Permute/shuffle APIs for integer and float vectors: `_mm512_permute_ps`, `_mm512_permutevar_epi32`, `_mm512_permutexvar_{epi32,ps}`, `_mm512_permutex2var_{epi32,ps}`, `_mm512_mask2_permutex2var_*`, `_mm512_shuffle_{epi32,ps,i32x4,f32x4}`, and AVX-512VL 256/128-bit variants.
- Extract/insert and duplicate-lane operations: `_mm512_extractf32x4_ps`, `_mm512_extracti32x4_epi32`, `_mm512_insert{i32x4,f32x4}`, `_mm512_moveldup_ps`, `_mm512_movehdup_ps`, plus 256-bit masked variants.

The immediate-operand APIs are tested with Rust const generics such as `<_MM_PERM_AADD>`, `<0b00_00_11_11>`, and lane indexes like `<1>`.

### Casts, broadcasts, blends, unpacking, alignment, and bitwise operations

The middle section validates representation-preserving casts and lane replication:

- `_mm512_castps{128,256}_ps512`, `_mm512_zextps{128,256}_ps512`, `_mm512_castps512_ps{128,256}`, `_mm512_castps_pd`, and `_mm512_castps_si512`.
- Broadcasts from 128-bit or scalar lanes: `_mm512_broadcastd_epi32`, `_mm512_broadcastss_ps`, `_mm512_broadcast_i32x4`, `_mm512_broadcast_f32x4`, plus AVX-512VL masked forms.
- Mask blends for epi32 and ps lanes.
- Unpack high/low epi32 and ps, alignment with `_mm*_alignr_epi32`, and bitwise `_mm*_and_epi32`, `_mm512_and_si512`, `_mm*_or_epi32`, `_mm512_or_si512`, `_mm*_xor_epi32`, `_mm512_xor_si512`, and `_mm*_andnot_epi32`.

These tests emphasize mask merge behavior, mask-zero behavior, and lane ordering for `set`, `setr`, unpack, shuffle, and cast operations.

### Mask register and mask-producing operations

The chunk directly tests mask conversion and k-register-style operations:

- `_cvtmask16_u32`, `_cvtu32_mask16`, `_mm512_int2mask`, `_mm512_mask2int`, `_load_mask16`, and `_store_mask16`.
- `_mm512_kand`, `_kand_mask16`, `_mm512_kor`, `_kor_mask16`, `_mm512_kxor`, `_kxnor_mask16`, `_mm512_knot`, `_mm512_kandn`, `_mm512_kunpackb`, and `_mm512_kmov`.
- Mask condition tests `_kortest_mask16_u8`, `_kortestc_mask16_u8`, `_kortestz_mask16_u8`, `_mm512_kortestc`, and `_mm512_kortestz`.
- Mask shifts `_kshiftli_mask16` and `_kshiftri_mask16`, including boundary immediates 15, 16, and 17.
- Vector test-mask operations `_mm512_test_epi32_mask`, `_mm512_testn_epi32_mask`, and AVX-512VL 256/128-bit masked variants.

### Streaming, reductions, compress/expand, and conversion stores

The latter section covers memory and horizontal behavior:

- Non-temporal stores `_mm512_stream_ps`, `_mm512_stream_pd`, `_mm512_stream_si512` and stream load `_mm512_stream_load_si512`. The non-temporal store tests are `#[cfg_attr(miri, ignore)]` because inline assembly is not supported by Miri, and they call `_mm_sfence()` after the unsafe store.
- Reductions for 512-bit vectors: add, multiply, max, min, and/or over `epi32`, unsigned `epu32`, and `ps`, including masked forms.
- Compress/expand register operations and unaligned compress stores for epi32, epi64, ps, and pd across 512/256/128-bit widths.
- Unaligned and aligned load/store tests for epi32, `si512`, and ps.
- Narrowing store conversions from epi32 to epi16 or epi8: `_mm512_mask_cvtepi32_storeu_epi16`, signed saturation `_cvtsepi32`, unsigned saturation `_cvtusepi32`, and AVX-512VL 256/128-bit variants.

The conversion-store tests use `i32::MAX`, `i16::MAX`, `i8::MAX`, and `u{8,16}::MAX as i*` expectations to verify saturating behavior.

### Scalar floating-point AVX-512F tests

The visible tail moves into 128-bit scalar `ss` and `sd` AVX-512F operations:

- Masked move, add, subtract, multiply, divide for `ss` and `sd`.
- Masked max/min and sqrt for scalar single and double.
- Approximate reciprocal and reciprocal-square-root `rcp14`/`rsqrt14` for scalar single and double, including masked and mask-zero forms.
- `getexp` and `getmant` scalar variants, using constants such as `_MM_MANT_NORM_1_2` and `_MM_MANT_SIGN_SRC`.
- The start of `roundscale` scalar testing: `_mm_roundscale_ss` is complete, while `_mm_mask_roundscale_ss` is cut by the chunk boundary.

## Control Flow and State

There is no complex control flow in this chunk. Each test follows a direct arrange-act-assert pattern:

- Construct source vectors, scalar values, masks, and optional memory buffers.
- Invoke one intrinsic, often once with a zero mask and once with an all-lanes or partial mask.
- Compare the result with an expected vector, scalar mask, or memory array.

State is local to each test. The chunk uses stack arrays and local aligned structs for memory tests, local `__mmask8`/`__mmask16` values for mask tests, and temporary vectors for lane operations. Unsafe blocks appear in pointer-based loads/stores, stream operations, mask load/store helpers, and conversion stores; they are localized around the intrinsic call. Non-temporal store tests modify aligned stack memory and use `_mm_sfence()` before reading it back.

## Dependencies

- The enclosing test module and imports are outside this chunk: `stdarch_test::simd_test`, `crate::core_arch::x86::*`, `crate::hint::black_box`, and `crate::mem`.
- Assertion helpers such as `assert_eq_m512`, `assert_eq_m512i`, `assert_eq_m512d`, `assert_eq_m256`, `assert_eq_m256i`, `assert_eq_m128`, `assert_eq_m128i`, and `assert_eq_m128d` are defined elsewhere in the test module or shared test support.
- Element extraction helpers used by stream tests, such as `get_m512`, `get_m512d`, and `get_m512i`, are defined outside this line range.
- The production intrinsic implementations, target-feature annotations, const-generic immediate validation, and LLVM intrinsic bindings live earlier in `avx512f.rs`.
- Running these tests depends on the `stdarch_test` harness selecting hardware/emulator support for `avx512f` and, for VL tests, `avx512vl`.

## Risks

- Mask lane ordering is easy to regress. The tests use different mask widths and lane counts for 512/256/128-bit forms, and expected vectors rely on the exact interaction between `_mm*_set` ordering, `_mm*_setr` ordering, and mask bit numbering.
- Pointer and alignment tests rely on local alignment wrappers. Changing aligned load/store tests without preserving `#[repr(align(64))]` or the correct pointer cast can introduce undefined behavior or test the wrong intrinsic contract.
- Several tests exercise unsafe memory writes into vector temporaries through casts such as `&mut r as *mut _ as *mut i16` or `*mut i8`. These are intended test idioms, but they are sensitive to destination size and mask width.
- Streaming store tests have runtime/environment sensitivity: they require AVX-512F, use non-temporal stores, need the explicit fence, and are ignored under Miri.
- Floating-point approximation tests for `rcp14`, `rsqrt14`, `getexp`, `getmant`, and scalar min/max use simple exact values. They are useful smoke tests but do not cover NaNs, signed zero, denormals, rounding modes, or exception behavior.
- A likely copy/paste hazard is visible in `test_mm512_mask_reduce_or_epi32`, which calls `_mm512_mask_reduce_and_epi32` while the test name suggests `_mm512_mask_reduce_or_epi32`. This may be intentional legacy coverage or an existing bug outside this worker's scope; the chunk report records it but does not modify code.

## Unresolved Cross-Chunk References

- The line range starts immediately after most of `test_mm512_loadu_ps`; only the closing boundary context is visible before the first full test, `test_mm512_storeu_ps`.
- The enclosing `#[cfg(test)] mod tests` declaration, imports, and helper definitions are before line 52878.
- Public intrinsic definitions and target-feature contracts for all tested APIs are outside this chunk, earlier in `avx512f.rs`.
- The range ends mid-test inside `test_mm_mask_roundscale_ss`; its second expected value, final assertion, closing brace, subsequent `test_mm_maskz_roundscale_ss`, and scalar double `roundscale` tests continue after line 60125.
- Broader per-file conclusions, checklist state, and any final merged report are intentionally outside this worker chunk.


### chunk_4be880c00f95_0012 lines 60126-62626

# Chunk Research: chunk_4be880c00f95_0012

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512f.rs`
Line range: 60126-62626

## Scope

This chunk is the final slice of `avx512f.rs` and is inside the `#[cfg(test)] mod tests` module that begins earlier in the file. It contains AVX-512F runtime/const tests for scalar `ss`/`sd` operations, rounding variants, masked and zero-masked scalar forms, 32-bit scalar conversion forms, selected 512-bit extraction/shuffle helpers, and the final masked `expandloadu` tests. The chunk ends with the closing brace for the test module and source file.

## APIs Covered

- Scalar round/scale tests:
  - `_mm_maskz_roundscale_ss`, `_mm_roundscale_sd`, `_mm_mask_roundscale_sd`, `_mm_maskz_roundscale_sd`.
  - `_mm_scalef_ss`, `_mm_mask_scalef_ss`, `_mm_maskz_scalef_ss`.
  - `_mm_scalef_sd`, `_mm_mask_scalef_sd`, `_mm_maskz_scalef_sd`.
- Scalar fused multiply-add/subtract tests:
  - Mask and maskz forms for `_mm_*_fmadd_ss/sd`, `_mm_*_fmsub_ss/sd`, `_mm_*_fnmadd_ss/sd`, and `_mm_*_fnmsub_ss/sd`.
  - Mask3 forms where the masked-off value is expected to come from the third operand.
  - Round-control variants using `_MM_FROUND_TO_NEAREST_INT | _MM_FROUND_NO_EXC`.
- Scalar arithmetic with explicit rounding:
  - `_mm_add_round_ss/sd`, `_mm_sub_round_ss/sd`, `_mm_mul_round_ss/sd`, `_mm_div_round_ss/sd`.
  - Mask and maskz variants for each operation.
- Scalar min/max/sqrt/getexp/getmant/roundscale/scalef with explicit rounding:
  - `_mm_max_round_ss/sd`, `_mm_min_round_ss/sd`, `_mm_sqrt_round_ss/sd`, `_mm_getexp_round_ss/sd`, `_mm_getmant_round_ss/sd`, `_mm_roundscale_round_ss/sd`, `_mm_scalef_round_ss/sd`.
  - Mask and maskz variants.
- Fixup immediate tests:
  - `_mm_fixupimm_ss/sd`, `_mm_mask_fixupimm_ss/sd`, `_mm_maskz_fixupimm_ss/sd`.
  - `_mm_fixupimm_round_ss/sd`, `_mm_mask_fixupimm_round_ss/sd`, `_mm_maskz_fixupimm_round_ss/sd`.
- Scalar conversion tests:
  - Masked `ss`/`sd` cross-conversions: `_mm_mask_cvtss_sd`, `_mm_maskz_cvtss_sd`, `_mm_mask_cvtsd_ss`, `_mm_maskz_cvtsd_ss`.
  - Rounded cross-conversions: `_mm_cvt_roundss_sd`, `_mm_mask_cvt_roundss_sd`, `_mm_maskz_cvt_roundss_sd`, `_mm_cvt_roundsd_ss`, `_mm_mask_cvt_roundsd_ss`, `_mm_maskz_cvt_roundsd_ss`.
  - Float-to-integer conversion aliases and unsigned variants: `_mm_cvt_roundss_si32`, `_mm_cvt_roundss_i32`, `_mm_cvt_roundss_u32`, `_mm_cvtss_i32`, `_mm_cvtss_u32`, `_mm_cvt_roundsd_si32`, `_mm_cvt_roundsd_i32`, `_mm_cvt_roundsd_u32`, `_mm_cvtsd_i32`, `_mm_cvtsd_u32`.
  - Integer-to-float scalar insertions: `_mm_cvt_roundi32_ss`, `_mm_cvt_roundsi32_ss`, `_mm_cvt_roundu32_ss`, `_mm_cvti32_ss`, `_mm_cvti32_sd`, `_mm_cvtu32_ss`, `_mm_cvtu32_sd`.
  - Truncating conversions: `_mm_cvtt_roundss_si32`, `_mm_cvtt_roundss_i32`, `_mm_cvtt_roundss_u32`, `_mm_cvttss_i32`, `_mm_cvttss_u32`, `_mm_cvtt_roundsd_si32`, `_mm_cvtt_roundsd_i32`, `_mm_cvtt_roundsd_u32`, `_mm_cvttsd_i32`, `_mm_cvttsd_u32`.
- Compare/extract/shuffle tests:
  - `_mm_comi_round_ss`, `_mm_comi_round_sd`.
  - `_mm512_cvtsi512_si32`, `_mm512_cvtss_f32`, `_mm512_cvtsd_f64`.
  - `_mm512_shuffle_pd`, `_mm512_mask_shuffle_pd`, `_mm512_maskz_shuffle_pd`.
- Masked expand-load tests:
  - 512-bit AVX-512F forms for `epi32`, `epi64`, `ps`, and `pd`.
  - 256-bit and 128-bit AVX-512VL forms for the same element families.
  - Each family tests both merge-masked `_mask_expandloadu_*` and zero-masked `_maskz_expandloadu_*` forms where available in this chunk.

## Control Flow

The control flow is flat test execution. Each item is a standalone `#[simd_test(enable = "...")]` function that constructs input vectors, calls one intrinsic, constructs the expected result, and compares with an assertion helper or scalar `assert_eq!`.

The dominant pattern is:

1. Build vector inputs with `_mm_set*`, `_mm256_set*`, or `_mm512_set*`.
2. Call the intrinsic once with a zero mask to verify source preservation or zeroing.
3. Call the same intrinsic with an all-lanes mask to verify the active operation.
4. Compare with typed equality helpers such as `assert_eq_m128`, `assert_eq_m128d`, `assert_eq_m128i`, `assert_eq_m256*`, or `assert_eq_m512*`.

For scalar `ss` and `sd` intrinsics, expected vectors intentionally preserve upper lanes from the pass-through operand while changing only the low scalar element. For mask3 FMA-family forms, masked-off results come from the third operand, and the tests encode that distinction directly.

The expand-load tests use mask bit patterns to verify that only active lanes consume consecutive memory elements. Inactive lanes keep `src` for merge-masked forms or become zero for maskz forms. Pointer operands are wrapped in `black_box` and passed through `unsafe` calls.

## State and Data

There is no persistent module state in this chunk. Test-local state consists of:

- Vector operands `a`, `b`, `c`, and `src`.
- Mask literals such as `0`, `0b11111111`, `0b11101000`, and `0b11101000_11001010`.
- Immediate const generics for rounding, mantissa normalization/sign mode, fixup control, shuffle control, and comparison predicates.
- Stack or static slice literals used as expand-load sources.

Important data semantics visible in the expected values:

- Masked-off scalar lanes preserve the old scalar element for merge-masked forms.
- Maskz scalar forms zero the low scalar element when the relevant mask bit is clear while retaining upper lanes according to scalar intrinsic semantics.
- Rounded float-to-int conversion tests intentionally cover negative fractional values. Unsigned conversions from negative inputs expect `u32::MAX`, matching hardware invalid-result behavior under the tested mode.
- Fixup tests use `f32::NAN`/`f64::NAN`, maximum finite float values, and immediate `5` to verify special-case replacement with `-0.0`.
- Expand-load expected vectors encode compressed memory consumption order, not direct lane-indexed loads.

## Dependencies

This chunk depends on test scaffolding declared earlier in the same file:

- The enclosing `mod tests`, `stdarch_test::simd_test`, and imports from `core_arch`.
- Equality helpers for each vector width and element type.
- Constructors, constants, and intrinsic definitions defined earlier in `avx512f.rs` or imported through the x86/x86_64 architecture modules.
- `crate::hint::black_box` for preventing pointer-load tests from being optimized into less realistic forms.

Feature-gating dependencies are explicit in each test:

- Most tests require `#[simd_test(enable = "avx512f")]`.
- 128-bit and 256-bit expand-load tests require `#[simd_test(enable = "avx512f,avx512vl")]`.

The intrinsic APIs being tested are defined outside this chunk, so this chunk validates behavior but does not expose new public APIs itself.

## Risks and Edge Cases

- The requested line range starts in the middle of `test_mm_mask_roundscale_ss`; lines 60126-60128 only cover the second assertion of that test. Full understanding of that test requires the immediately preceding chunk.
- Many tests use all-lanes masks such as `0b11111111` even for scalar operations where only the low mask bit is semantically relevant. This is useful coverage for "active" behavior but does not distinguish high mask bits.
- Expected `u32::MAX` results for negative float-to-unsigned conversions are architecture/instruction-semantics sensitive and rely on the selected rounding/exception modes.
- `-0.0` expectations in fixup tests are sign-sensitive. Assertion helpers must preserve or intentionally compare signed-zero semantics for those checks to be meaningful.
- The unsafe expand-load calls depend on the mask consuming no more elements than the backing slice contains. The masks chosen in this chunk appear sized to the number of active lanes, but changes to masks or expected order could silently create out-of-bounds reads.
- AVX-512VL tests expand the dependency surface beyond base AVX-512F. On machines or runners without AVX-512VL, those tests must be skipped by `simd_test` feature dispatch.
- This chunk closes the test module and file. Any missing brace or conditional-compilation mismatch before this chunk can affect all tests here.

## Unresolved Cross-Chunk References

- The beginning of `test_mm_mask_roundscale_ss` is in the previous chunk; this chunk starts at its final expected value and assertion.
- The definitions of all tested intrinsics, constants, vector aliases, and helper assertion functions are earlier in `avx512f.rs` or in shared `core_arch` test infrastructure.
- The behavior of `#[simd_test]`, especially CPU-feature dispatch and skip behavior, is external to this source chunk.
- Earlier chunks contain corresponding packed/vector tests for many of the same intrinsic families. This chunk appears to finish the scalar and tail coverage, but whole-file synthesis should correlate these tests with the actual intrinsic definitions and earlier packed variants.

