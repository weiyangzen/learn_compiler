# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/avx512bw.rs

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_0610521f37ee_0001: lines 1-4986
- chunk_af8a87875f44_0002: lines 4987-10302
- chunk_a9c290e3f154_0003: lines 10303-16107
- chunk_744ca16edbfb_0004: lines 16108-22274

## Synthesized Findings

### chunk_0610521f37ee_0001 lines 1-4986

# Chunk Research: chunk_0610521f37ee_0001

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512bw.rs`
Line range: 1-4986

## Scope

This chunk is the opening slice of Rust's `core_arch` AVX-512BW x86 intrinsic implementation. It imports SIMD vector types/helpers, x86 intrinsic definitions, low-level SIMD intrinsics, and `ptr`; within this range `ptr` is only a forward dependency for later code outside the chunk.

The visible API surface is a large set of stable AVX-512BW byte/word intrinsics for `__m512i`, plus AVX-512VL masked forms for `__m256i` and `__m128i`. The chunk covers arithmetic, saturation arithmetic, min/max, multiply, and comparison mask operations on packed 8-bit and 16-bit integer lanes. Most functions are `pub const fn` guarded by `#[target_feature(enable = "avx512bw")]` or `#[target_feature(enable = "avx512bw,avx512vl")]` and `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`; the rounded high multiply family `_mm*_mulhrs_epi16` is non-const in this range because it calls an LLVM intrinsic wrapper declared later in the same source file.

The range ends in the attributes for `_mm512_cmp_epi8_mask<const IMM8: i32>` but before that function's signature on line 4989. Therefore the requested slice is not a complete Rust module fragment, even though the last fully defined function is `_mm_mask_cmp_epi16_mask` ending on line 4978.

## APIs Defined

- Lines 18-218 define absolute-value intrinsics for packed signed `i16` and `i8`: `_mm512_abs_epi16`, `_mm512_abs_epi8`, and masked/maskz 512-bit, 256-bit, and 128-bit variants. The 512-bit base functions compute `a > 0 ? a : -a`; narrower masked variants reuse existing SSSE3/AVX2 base intrinsics such as `_mm_abs_epi16`, `_mm_abs_epi8`, `_mm256_abs_epi16`, and `_mm256_abs_epi8`.
- Lines 230-1439 define wrapping add/sub and saturating add/sub for packed `i16` and `i8`: `_mm512_add_epi16`, `_mm512_add_epi8`, `_mm512_sub_epi16`, `_mm512_sub_epi8`, `_mm512_adds_*`, and `_mm512_subs_*`, plus masked/maskz variants for 512/256/128-bit widths. Unsigned saturation uses `u16x32`/`u8x64`; signed saturation uses `i16x32`/`i8x64`.
- Lines 1454-1880 define 16-bit multiply families. `_mm512_mulhi_epu16` and `_mm512_mulhi_epi16` widen lanes to 32-bit, multiply, shift right 16, then narrow back. `_mm512_mulhrs_epi16` calls `vpmulhrsw` for signed high rounded multiply. `_mm512_mullo_epi16` uses lane-wise multiply and keeps the low 16 bits. All have 512/256/128 masked and maskz variants.
- Lines 1895-2696 define packed min/max for unsigned and signed `u16`, `u8`, `i16`, and `i8` lanes. Base 512-bit functions call `simd_imax` or `simd_imin`; masked forms select between computed values and `src` or zero vectors.
- Lines 2711-4427 define fixed-predicate comparison mask intrinsics for `<`, `>`, `<=`, `>=`, `==`, and `!=` over signed and unsigned 8-bit/16-bit lanes. Unmasked variants generally compute the predicate directly with `simd_lt`, `simd_gt`, `simd_le`, `simd_ge`, `simd_eq`, or `simd_ne` and return `simd_bitmask(...)`. Masked variants delegate to the generic immediate compare helpers using constants such as `_MM_CMPINT_LT`, `_MM_CMPINT_LE`, `_MM_CMPINT_NLE`, `_MM_CMPINT_NLT`, `_MM_CMPINT_EQ`, and `_MM_CMPINT_NE`.
- Lines 4440-4978 define generic immediate comparison helpers for unsigned 16-bit, unsigned 8-bit, and signed 16-bit lanes: `_mm512_cmp_epu16_mask`, `_mm512_mask_cmp_epu16_mask`, `_mm256_cmp_epu16_mask`, `_mm256_mask_cmp_epu16_mask`, `_mm_cmp_epu16_mask`, `_mm_mask_cmp_epu16_mask`, the corresponding `epu8` set, and the corresponding `epi16` set. Each takes `const IMM8: i32`, enforces `static_assert_uimm_bits!(IMM8, 3)`, and maps values 0-7 to equal, less-than, less-or-equal, false, not-equal, greater-or-equal, greater-than, and true.
- Lines 4980-4986 begin the documentation and attributes for `_mm512_cmp_epi8_mask<const IMM8: i32>`, but that API is not fully visible in this chunk.

All visible public functions are safe Rust APIs whose bodies contain internal `unsafe` blocks for vector reinterpretation and SIMD intrinsic calls. The public safety contract is enforced by `#[target_feature]`; callers must execute these intrinsics only when the corresponding CPU features are available or from a context already compiled with those features.

## Control Flow

The chunk has no loops and no external I/O. Most control flow is a shallow wrapper pattern:

1. Convert `__m512i`, `__m256i`, or `__m128i` into a lane-typed SIMD vector with methods such as `as_i16x32`, `as_u8x64`, or `as_i8x16`.
2. Compute a lane-wise operation with `simd_add`, `simd_sub`, `simd_saturating_add`, `simd_saturating_sub`, `simd_mul`, `simd_shr`, `simd_imax`, `simd_imin`, or comparison helpers.
3. For writemask functions, use `simd_select_bitmask(k, computed, src_lanes)` so disabled lanes preserve `src`.
4. For zeromask functions, use `simd_select_bitmask(k, computed, ZERO)` so disabled lanes become zero.
5. Reinterpret the result back to the Intel intrinsic return type with `transmute` or `.as_m512i()`.

The generic immediate compare functions contain the main branch-like logic in this slice. Their `match IMM8` arms encode the Intel compare immediate semantics; masked variants first expand the input mask to all-ones/all-zeroes lane vectors and combine it with the selected predicate via `simd_and`. The `_ =>` arm represents immediate value 7 after the 3-bit assertion and returns all-true or the input mask.

Fixed-predicate masked comparison wrappers are intentionally thin and call the generic immediate compare functions. This creates local dependencies where earlier fixed wrappers call generic helpers defined later in this same chunk.

## State And Data Effects

- The functions are pure vector computations. They do not mutate memory, global state, CPU flags visible to Rust, or the input vectors.
- Mask arguments are value state only. `__mmask8`, `__mmask16`, `__mmask32`, and `__mmask64` choose which byte/word lanes are updated and which are copied or zeroed.
- Results are lane-local except for `simd_bitmask`, which compresses per-lane comparison booleans into an AVX-512 mask integer.
- Arithmetic follows the intrinsic family semantics: plain add/sub and low multiply wrap by lane width, saturating operations clamp to the signed or unsigned lane range, high multiply extracts upper 16 bits after widening, and rounded high multiply is delegated to the target intrinsic `vpmulhrsw`.
- The chunk relies on Rust const-eval support for most intrinsics. The non-const `mulhrs` functions are the visible exception.

## Dependencies

- `crate::core_arch::simd::*` supplies lane vector types such as `i16x32`, `u16x32`, `i8x64`, `u8x64`, and their narrower AVX/VL counterparts.
- `crate::core_arch::x86::*` supplies public x86 SIMD types (`__m512i`, `__m256i`, `__m128i`, mask aliases) and lower-width intrinsics reused by mask wrappers, including SSSE3/SSE2/AVX2 helpers like `_mm_abs_epi16`, `_mm_add_epi8`, `_mm256_sub_epi16`, `_mm_mullo_epi16`, and `_mm256_mulhrs_epi16`.
- `crate::intrinsics::simd::*` supplies `simd_select`, `simd_select_bitmask`, `simd_bitmask`, `simd_cast`, arithmetic, comparison, min/max, shifts, and boolean operations.
- The `static_assert_uimm_bits!` macro and compare immediate constants such as `_MM_CMPINT_LT` are imported through the broader `core_arch`/x86 module context.
- `#[cfg_attr(test, assert_instr(...))]` depends on `stdarch_test::assert_instr` in test builds to verify expected instruction selection such as `vpabsw`, `vpaddb`, `vpsubusw`, `vpmulhuw`, `vpmaxsb`, and `vpcmp`.
- `_mm512_mulhrs_epi16` calls `vpmulhrsw`, whose extern declaration appears later in `avx512bw.rs` outside this requested range.
- `sources/rust/library/stdarch/crates/core_arch/src/x86/mod.rs` includes and re-exports this module for x86 targets. `sources/rust/library/stdarch/crates/core_arch/src/x86_64/avx512bw.rs` separately adds x86_64-only 64-bit mask conversion helpers.

## Risks And Invariants

- Lane type selection is an important invariant. Using signed vectors for unsigned min/max or comparison, or using an 8-bit mask width for a 16-bit 512-bit operation, would compile in some wrapper shapes but produce wrong masks or lane results.
- Mask width must match lane count: 512-bit `i16/u16` uses `__mmask32`, 512-bit `i8/u8` uses `__mmask64`, 256-bit word lanes use `__mmask16`, 256-bit byte lanes use `__mmask32`, 128-bit word lanes use `__mmask8`, and 128-bit byte lanes use `__mmask16`.
- Writemask and zeromask functions differ only in the inactive-lane source. Accidentally selecting zero for a writemask variant or `src` for a maskz variant would be a silent semantic regression.
- Immediate compare functions depend on the exact Intel predicate mapping for values 0-7. The `static_assert_uimm_bits!(IMM8, 3)` guard is part of the public compile-time contract and should remain aligned with `#[rustc_legacy_const_generics(...)]`.
- `_mm512_mulhi_epi16` uses signed 32-bit widening and arithmetic shift; `_mm512_mulhi_epu16` uses unsigned widening and logical shift. Mixing those implementations changes negative-lane behavior.
- Absolute value of the minimum signed lane follows the underlying two's-complement/wrapping intrinsic behavior, not mathematical unbounded absolute value. Tests and documentation should account for that edge case.
- Instruction assertion attributes are part of codegen validation. Rewriting a function to a semantically equivalent form can still break stdarch tests if LLVM no longer emits the asserted instruction.
- This chunk starts a very large module and ends mid-API. Local syntax or dependency analysis over only lines 1-4986 will report a dangling attribute/doc block at the end by design.

## Unresolved Cross-Chunk References

- The full definition of `_mm512_cmp_epi8_mask<const IMM8: i32>` starts at line 4989, just outside this chunk, followed by masked/narrower signed 8-bit immediate compare helpers.
- The declaration of `vpmulhrsw` used by `_mm512_mulhrs_epi16` is later in the same file around line 12769 and is outside this chunk.
- Tests for these intrinsics are not visible in lines 1-4986; only `assert_instr` annotations appear here.
- Later parts of `avx512bw.rs` likely use the imported `ptr` and define memory, shuffle, conversion, pack/unpack, load/store, and remaining AVX-512BW APIs not covered by this opening arithmetic/comparison slice.
- Feature gating and module export behavior also depend on surrounding files such as `x86/mod.rs`, `x86_64/mod.rs`, and target-specific cfg logic outside this chunk.


### chunk_af8a87875f44_0002 lines 4987-10302

# Chunk Research: chunk_af8a87875f44_0002

Source: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512bw.rs`

Line range: 4987-10302

## Scope

This chunk covers a large middle section of the AVX-512BW x86 intrinsic definitions. It starts at the signed 8-bit compare-mask family and ends at the masked 128-bit `shufflehi_epi16` wrapper. The next visible API after the chunk boundary is `_mm512_shuffle_epi8`, so byte shuffle APIs are not covered here except as an unresolved continuation.

Most functions are public Rust wrappers for Intel intrinsics with `#[target_feature]`, `#[stable(feature = "stdarch_x86_avx512", since = "1.89")]`, and, for many pure-SIMD implementations, `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`. Full-width 512-bit entry points generally require `avx512bw`; 256-bit and 128-bit AVX-512 mask/VL variants generally require `avx512bw,avx512vl`.

## APIs In This Chunk

### Signed 8-bit compare masks

Lines 4989-5156 define:

- `_mm512_cmp_epi8_mask`, `_mm512_mask_cmp_epi8_mask`
- `_mm256_cmp_epi8_mask`, `_mm256_mask_cmp_epi8_mask`
- `_mm_cmp_epi8_mask`, `_mm_mask_cmp_epi8_mask`

These compare packed signed bytes and return lane masks (`__mmask64`, `__mmask32`, or `__mmask16`). The immediate operand is a const generic `IMM8: i32` validated with `static_assert_uimm_bits!(IMM8, 3)` and legacy-const-generic metadata.

The comparison mapping is implemented directly:

- `0`: equal
- `1`: less-than
- `2`: less-or-equal
- `3`: false
- `4`: not-equal
- `5`: greater-or-equal
- `6`: greater-than
- `7`: true

Masked forms materialize `k1` into an all-ones/zero vector with `simd_select_bitmask`; active lanes are then ANDed with the comparison result. For `IMM8 == 7`, masked forms return the input mask; for `IMM8 == 3`, they return zero.

### Scalar reductions over 16-bit and 8-bit lanes

Lines 5170-5887 define reductions for 256-bit and 128-bit vectors:

- Add: `_mm256_reduce_add_epi16`, `_mm256_mask_reduce_add_epi16`, `_mm_reduce_add_epi16`, `_mm_mask_reduce_add_epi16`, and equivalent `epi8` variants.
- Bitwise AND: `_mm256_reduce_and_epi16`, `_mm256_mask_reduce_and_epi16`, `_mm_reduce_and_epi16`, `_mm_mask_reduce_and_epi16`, and equivalent `epi8` variants.
- Signed max/min: `reduce_max_epi16`, `reduce_max_epi8`, `reduce_min_epi16`, `reduce_min_epi8`, with masked variants.
- Unsigned max/min: `reduce_max_epu16`, `reduce_max_epu8`, `reduce_min_epu16`, `reduce_min_epu8`, with masked variants.
- Multiply: `reduce_mul_epi16`, `reduce_mul_epi8`, with masked variants.
- Bitwise OR: `reduce_or_epi16`, `reduce_or_epi8`, with masked variants.

The unmasked forms convert `__m256i`/`__m128i` into the corresponding SIMD vector type and call `simd_reduce_*`. Masked forms select inactive lanes to the operation identity before reduction:

- Add and OR use zero.
- Multiply uses one.
- AND uses all ones via `_mm256_set1_epi64x(-1)` or `_mm_set1_epi64x(-1)` reinterpreted at lane width.
- Signed max uses type minimum (`-32768` for `i16`, `-128` for `i8`).
- Signed min uses type maximum (`0x7fff` for `i16`, `0x7f` for `i8`).
- Unsigned max uses zero.
- Unsigned min uses all-bits-one (`0xffff`, `0xff`).

The return type is the scalar lane type (`i16`, `i8`, `u16`, or `u8`), so these functions collapse vector state into one Rust integer.

### Unaligned loads/stores and masked memory operations

Lines 5899-6312 define unaligned loads and stores for packed 16-bit and 8-bit elements:

- Plain unaligned loads: `_mm512_loadu_epi16`, `_mm256_loadu_epi16`, `_mm_loadu_epi16`, `_mm512_loadu_epi8`, `_mm256_loadu_epi8`, `_mm_loadu_epi8`.
- Plain unaligned stores: `_mm512_storeu_epi16`, `_mm256_storeu_epi16`, `_mm_storeu_epi16`, `_mm512_storeu_epi8`, `_mm256_storeu_epi8`, `_mm_storeu_epi8`.
- Masked and zero-masked unaligned loads for all 512/256/128 widths and both element widths.
- Masked unaligned stores for all 512/256/128 widths and both element widths.

Plain forms use `ptr::read_unaligned` and `ptr::write_unaligned` after casting element pointers to vector pointer types. Masked forms convert the architectural mask to an all-ones/zero vector and use `simd_masked_load!` or `simd_masked_store!` with `SimdAlign::Unaligned`.

Zero-masked loads delegate to the writemask load with `_mm512_setzero_si512`, `_mm256_setzero_si256`, or `_mm_setzero_si128` as `src`.

### Multiply-add families

Lines 6324-6512 define:

- `_mm512_madd_epi16` and masked/zero-masked 512/256/128 variants.
- `_mm512_maddubs_epi16` and masked/zero-masked 512/256/128 variants.

The full-width `_mm512_madd_epi16` explicitly calls `vpmaddwd` via the x86 intrinsic and `transmute`. The comment says this avoids optimizer rewriting that would prevent `vpmaddwd` from being emitted in patterns such as Adler-32 widening addition.

The 512-bit unsigned-byte/signed-byte saturated multiply-add uses `vpmaddubsw`. Lower-width masked wrappers call existing lower-width base intrinsics such as `_mm256_madd_epi16`, `_mm_madd_epi16`, `_mm256_maddubs_epi16`, and `_mm_maddubs_epi16`, then apply `simd_select_bitmask`.

### Packing and saturation

Lines 6527-7059 define signed and unsigned pack operations:

- Signed saturation from 32-bit to 16-bit: `_mm512_packs_epi32`, plus masked/zero-masked 512/256/128 variants.
- Signed saturation from 16-bit to 8-bit: `_mm512_packs_epi16`, plus masked/zero-masked 512/256/128 variants.
- Unsigned saturation from 32-bit to 16-bit: `_mm512_packus_epi32`, plus masked/zero-masked 512/256/128 variants.
- Unsigned saturation from 16-bit to 8-bit: `_mm512_packus_epi16`, plus masked/zero-masked 512/256/128 variants.

The 512-bit base functions perform explicit clamping and lane reordering with `simd_imin`, `simd_imax`, casts, and constant `simd_shuffle!` index arrays. The shuffles preserve x86 pack ordering across 128-bit lanes rather than treating the entire vector as one linear sequence.

Masked forms compute the pack result and select it against `src`; zero-masked forms select it against zero vectors. Several lower-width masked forms delegate to existing lower-width `_mm256_*` or `_mm_*` pack intrinsics outside this exact implementation block.

### Unsigned averages

Lines 7074-7273 define average operations:

- `_mm512_avg_epu16` plus masked/zero-masked 512/256/128 wrappers.
- `_mm512_avg_epu8` plus masked/zero-masked 512/256/128 wrappers.

The base 512-bit implementations widen operands before adding, add one, then shift right by one, matching rounded unsigned average semantics. Results are cast back to the original lane width. Masked wrappers delegate to the base average and select against `src` or zero.

### 16-bit shifts

Lines 7287-8442 define 16-bit logical and arithmetic shifts:

- Scalar-count logical left: `_mm512_sll_epi16`, plus masked/zero-masked 512/256/128 variants.
- Immediate logical left: `_mm512_slli_epi16`, plus masked/zero-masked 512/256/128 variants.
- Per-lane variable logical left: `_mm512_sllv_epi16`, `_mm256_sllv_epi16`, `_mm_sllv_epi16`, plus masked/zero-masked variants.
- Scalar-count logical right: `_mm512_srl_epi16`, plus masked/zero-masked 512/256/128 variants.
- Immediate logical right: `_mm512_srli_epi16`, plus masked/zero-masked 512/256/128 variants.
- Per-lane variable logical right: `_mm512_srlv_epi16`, `_mm256_srlv_epi16`, `_mm_srlv_epi16`, plus masked/zero-masked variants.
- Scalar-count arithmetic right: `_mm512_sra_epi16`, plus masked/zero-masked 512/256/128 variants.
- Immediate arithmetic right: `_mm512_srai_epi16`, plus masked/zero-masked 512/256/128 variants.
- Per-lane variable arithmetic right: `_mm512_srav_epi16`, `_mm256_srav_epi16`, `_mm_srav_epi16`, plus masked/zero-masked variants.

Scalar-count variants call architecture intrinsics such as `vpsllw`, `vpsrlw`, and `vpsraw`. Immediate forms use const generics and validate 8-bit immediates. Logical immediate shifts return zero when the shift is at least the lane bit width. Arithmetic right immediate shifts clamp effective shifts to preserve sign semantics for large counts.

Per-lane variable shifts guard against oversized lane counts using `simd_lt(count, u16::BITS)` or equivalent logic. Oversized logical variable shifts yield zero; arithmetic variable shifts preserve signed semantics by using signed vectors and an overflow-safe selected count/result path.

One visible inconsistency is that `_mm512_srli_epi16` and `_mm512_mask_srli_epi16` use `const IMM8: u32`, while several lower-width `srli` masked forms use `const IMM8: i32`; a local comment says the document verifier appears incorrect. This is a cross-version/API consistency risk.

### Permutex operations

Lines 8456-8758 define 16-bit permute operations:

- Two-source permutex: `_mm512_permutex2var_epi16`, `_mm512_mask_permutex2var_epi16`, `_mm512_maskz_permutex2var_epi16`, `_mm512_mask2_permutex2var_epi16`, and corresponding 256/128 variants.
- Single-source permutex: `_mm512_permutexvar_epi16`, `_mm512_mask_permutexvar_epi16`, `_mm512_maskz_permutexvar_epi16`, and corresponding 256/128 variants.

The implementation uses architecture intrinsics such as `vpermi2w`, `vpermt2w`, `vpermw`, and width-specific variants, then applies mask selection. The `mask2` variants differ from normal mask wrappers: inactive lanes are copied from the `idx` operand rather than a separate `src` or zero.

Some `assert_instr` annotations are broad (`vperm`) where codegen may choose either `vpermi2w` or `vpermt2w`.

### Mask blend, broadcast, unpack, move, and set1

Lines 8773-9957 define:

- Mask blends for 16-bit and 8-bit lanes: `_mm512_mask_blend_epi16`, `_mm256_mask_blend_epi16`, `_mm_mask_blend_epi16`, and equivalent `epi8` variants.
- Broadcast low word/byte from an `__m128i`: `_mm512_broadcastw_epi16`, `_mm512_broadcastb_epi8`, plus masked/zero-masked 512/256/128 wrappers.
- Unpack high/low 16-bit and 8-bit lanes across 128-bit lanes: `_mm512_unpackhi_epi16`, `_mm512_unpackhi_epi8`, `_mm512_unpacklo_epi16`, `_mm512_unpacklo_epi8`, plus masked/zero-masked 512/256/128 wrappers.
- Masked moves for 16-bit and 8-bit lanes: `_mm512_mask_mov_epi16`, `_mm512_maskz_mov_epi16`, lower widths, and equivalent `epi8` variants.
- Masked scalar splat/set1 for 16-bit and 8-bit lanes: `_mm512_mask_set1_epi16`, `_mm512_maskz_set1_epi16`, lower widths, and equivalent `epi8` variants.

Blends are pure `simd_select_bitmask` operations selecting `b` when the corresponding mask bit is set and `a` otherwise. Broadcast base functions use `_mm512_castsi128_si512` and constant `simd_shuffle!` patterns to replicate lane 0. Unpack base functions use explicit `simd_shuffle!` index arrays that implement high/low interleaving within each 128-bit lane.

Masked move and set1 functions are thin select wrappers over existing vector values or scalar splats created by `_mm*_set1_epi16` and `_mm*_set1_epi8`.

### Shuffle high/low 16-bit lanes

Lines 9973-10302 define:

- `_mm512_shufflelo_epi16`, `_mm512_mask_shufflelo_epi16`, `_mm512_maskz_shufflelo_epi16`, plus 256/128 masked and zero-masked wrappers.
- `_mm512_shufflehi_epi16`, `_mm512_mask_shufflehi_epi16`, `_mm512_maskz_shufflehi_epi16`, plus 256/128 masked and zero-masked wrappers.

The 512-bit base implementations use `static_assert_uimm_bits!(IMM8, 8)` and `simd_shuffle!` index arrays derived from two-bit fields of `IMM8`. `shufflelo` permutes the low four 16-bit lanes in each 128-bit lane and copies the high four unchanged; `shufflehi` does the reverse. Lower-width wrappers delegate to `_mm256_shufflelo_epi16`, `_mm_shufflelo_epi16`, `_mm256_shufflehi_epi16`, or `_mm_shufflehi_epi16` and then apply writemask/zeromask selection.

The chunk ends immediately after `_mm_maskz_shufflehi_epi16`; the following byte shuffle family begins in the next chunk.

## Control Flow Patterns

Most functions are straight-line wrappers with a small number of recurring patterns:

- Convert `__m*` values to typed SIMD vectors with `.as_i8x*`, `.as_i16x*`, `.as_u8x*`, `.as_u16x*`, `.as_i32x*`, or `.as_m*`.
- Compute a base vector result using generic SIMD intrinsics, explicit x86 intrinsics, or an existing lower-width intrinsic.
- For writemask forms, use `simd_select_bitmask(k, computed, src)` to preserve inactive lanes.
- For zeromask forms, use `simd_select_bitmask(k, computed, ZERO)` or delegate to the writemask form with a zero source.
- For scalar masks returned from compares, use `simd_bitmask`.
- For immediates, validate with `static_assert_uimm_bits!` and branch on compile-time constants for x86-defined edge cases.

The only notable branching is within immediate compare/shift functions and the per-lane variable shift overflow guards.

## State And Side Effects

Most functions are pure value transformations with no persistent state. The only side-effecting APIs in this chunk are memory operations:

- Plain unaligned loads read from raw pointers.
- Plain unaligned stores write to raw pointers.
- Masked loads read only active lanes through `simd_masked_load!` semantics and fill inactive lanes from `src` or zero.
- Masked stores write active lanes through `simd_masked_store!`.

All memory functions are `unsafe`; callers are responsible for pointer validity, sufficient object size for active lanes, and Rust aliasing/provenance requirements. Alignment is explicitly not required.

## Dependencies

This chunk depends on module-level imports from the start of the file:

- `crate::core_arch::simd::*`
- `crate::core_arch::x86::*`
- `crate::intrinsics::simd::*`
- `crate::ptr`

Important local dependencies visible in the chunk include:

- SIMD helpers: `simd_select_bitmask`, `simd_select`, `simd_eq`, `simd_lt`, `simd_le`, `simd_ne`, `simd_ge`, `simd_gt`, `simd_and`, `simd_shl`, `simd_shr`, `simd_add`, `simd_cast`, `simd_bitmask`, `simd_shuffle!`, `simd_reduce_*`, `simd_imin`, `simd_imax`.
- Masked memory macros and alignment enum: `simd_masked_load!`, `simd_masked_store!`, `SimdAlign::Unaligned`.
- Vector aliases/constants: `i8x16`, `i8x32`, `i8x64`, `u8x16`, `u8x32`, `u8x64`, `i16x8`, `i16x16`, `i16x32`, `u16x8`, `u16x16`, `u16x32`, `i32x4`, `i32x8`, `i32x16`, and their `ZERO`/`splat` constructors.
- Architecture intrinsics: `vpmaddwd`, `vpmaddubsw`, `vpsllw`, `vpsrlw`, `vpsraw`, `vpermw`, `vpermw256`, `vpermw128`, and two-source permute intrinsics.
- Existing intrinsics outside this chunk: `_mm256_madd_epi16`, `_mm_madd_epi16`, `_mm256_maddubs_epi16`, `_mm_maddubs_epi16`, `_mm256_packs_epi32`, `_mm_packs_epi32`, `_mm256_packs_epi16`, `_mm_packs_epi16`, `_mm256_packus_epi32`, `_mm_packus_epi32`, `_mm256_packus_epi16`, `_mm_packus_epi16`, `_mm256_avg_epu16`, `_mm_avg_epu16`, `_mm256_avg_epu8`, `_mm_avg_epu8`, `_mm256_sll_epi16`, `_mm_sll_epi16`, `_mm256_srl_epi16`, `_mm_srl_epi16`, `_mm256_srli_epi16`, `_mm_srli_epi16`, `_mm256_sra_epi16`, `_mm_sra_epi16`, `_mm256_shufflelo_epi16`, `_mm_shufflelo_epi16`, `_mm256_shufflehi_epi16`, `_mm_shufflehi_epi16`, and set/cast helpers.

## Risks And Review Notes

- Raw pointer memory APIs are inherently unsafe. The code correctly uses unaligned reads/writes or masked memory macros, but the public contract still depends on caller-provided pointer validity and active-lane memory availability.
- Several `assert_instr` comments note expected instruction mismatches, for example `vmovups` used where comments say `vmovdqu16`/`vmovdqu8` should appear, and `vmovdqu*` where blend instructions are expected. These are likely test/codegen limitations but are relevant for instruction-level conformance.
- The mixed `u32` and `i32` const generic types in `srli_epi16` masked variants are visible and locally commented. This can surprise users and complicate generated documentation or test consistency.
- Many wrappers rely on lower-width intrinsics defined outside this chunk. Any behavioral mismatch in those external base functions propagates into the masked AVX-512VL wrappers here.
- Packing and unpacking are lane-order sensitive. The hand-written `simd_shuffle!` arrays are correctness-critical and must match x86 128-bit lane semantics.
- Reduction masked identities determine the result for an all-zero mask. This chunk implements mathematical identity behavior, but any documentation or test harness must verify this matches Intel intrinsic semantics for each operation.
- Functions implemented with generic SIMD plus `transmute` depend on vector layout compatibility among `__m*` and lane vector aliases. This is normal for `stdarch`, but changes to internal vector representations would be high risk.

## Unresolved Cross-Chunk References

- The chunk begins immediately after the signed 16-bit compare-mask family; the final lines before 4987 show the tail of a masked `epi16` compare. The full `epi16` compare API family must be researched in the previous chunk.
- Several lower-width base intrinsics called here are defined in other files or earlier chunks, including classic SSE/AVX2 arithmetic, pack, average, shift, broadcast, shuffle, and setzero/set1 helpers.
- The byte shuffle family starts just after line 10302 with `_mm512_shuffle_epi8`; its masked wrappers and related behavior are in the next chunk.
- The module-level test expectations use `assert_instr`; complete validation requires checking the repository's stdarch test setup and generated code checks outside this chunk.


### chunk_a9c290e3f154_0003 lines 10303-16107

# Chunk Research: chunk_a9c290e3f154_0003

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512bw.rs`  
Line range: 10303-16107

## Scope

This chunk covers the middle of Rust's `core_arch::x86::avx512bw` intrinsic definitions plus the beginning of the file-local test module. The public API portion starts at `_mm512_shuffle_epi8` and continues through byte-shuffle masks, bit-test masks, mask load/store and mask arithmetic helpers, 16-bit/8-bit narrowing and extension helpers, byte-lane shift/align helpers, and masked narrowing stores. The chunk then declares LLVM-backed extern intrinsics needed by this and earlier sections, opens `mod tests`, and includes a long run of tests for arithmetic, saturation, multiply, min/max, and comparison mask intrinsics.

The line range begins immediately after the preceding chunk's `_mm_maskz_shufflehi_epi16` implementation and ends in the middle of `test_mm256_cmpge_epi8_mask`; it is therefore not a complete Rust module by itself.

## APIs And Exports

Public AVX-512BW/VL wrappers visible in this chunk include these families:

- Byte shuffle APIs: `_mm512_shuffle_epi8`, `_mm512_mask_shuffle_epi8`, `_mm512_maskz_shuffle_epi8`, `_mm256_mask_shuffle_epi8`, `_mm256_maskz_shuffle_epi8`, `_mm_mask_shuffle_epi8`, and `_mm_maskz_shuffle_epi8`. The 512-bit base implementation calls the `vpshufb` LLVM intrinsic, while the 256-bit and 128-bit masked variants reuse lower-width shuffle helpers defined outside this chunk.
- Bit-test and bit-test-not mask APIs for 16-bit and 8-bit lanes: `_mm512_test_epi16_mask`, `_mm512_mask_test_epi16_mask`, `_mm256_test_epi16_mask`, `_mm256_mask_test_epi16_mask`, `_mm_test_epi16_mask`, `_mm_mask_test_epi16_mask`, and the matching `epi8` forms. `testn` variants mirror these names and return masks where `(a & b) == 0`.
- Unsafe mask memory helpers: `_store_mask64`, `_store_mask32`, `_load_mask64`, and `_load_mask32`, implemented with `ptr::write`/`ptr::read` for `__mmask64` and `__mmask32`.
- Sum-of-absolute-differences APIs: `_mm512_sad_epu8` and `dbsad` variants for 512/256/128 widths with unmasked, writemask, and zeromask forms. These use immediate const generics and `static_assert_uimm_bits!(IMM8, 8)`.
- Mask extraction and expansion APIs: `_mm512_movepi16_mask`, `_mm256_movepi16_mask`, `_mm_movepi16_mask`, `_mm512_movepi8_mask`, `_mm256_movepi8_mask`, `_mm_movepi8_mask`, `_mm512_movm_epi16`, `_mm256_movm_epi16`, `_mm_movm_epi16`, `_mm512_movm_epi8`, `_mm256_movm_epi8`, and `_mm_movm_epi8`.
- Scalar mask conversion and mask ALU APIs: `_cvtmask32_u32`, `_cvtu32_mask32`, `_kadd_mask32`, `_kadd_mask64`, `_kand_mask32`, `_kand_mask64`, `_knot_mask32`, `_knot_mask64`, `_kandn_mask32`, `_kandn_mask64`, `_kor_mask32`, `_kor_mask64`, `_kxor_mask32`, `_kxor_mask64`, `_kxnor_mask32`, and `_kxnor_mask64`.
- Mask test APIs: unsafe `_kortest_mask32_u8`, `_kortest_mask64_u8`, `_ktest_mask32_u8`, and `_ktest_mask64_u8`, plus safe predicate helpers `_kortestc_*`, `_kortestz_*`, `_ktestc_*`, and `_ktestz_*`.
- Mask shift and unpack APIs: `_kshiftli_mask32`, `_kshiftli_mask64`, `_kshiftri_mask32`, `_kshiftri_mask64`, `_mm512_kunpackw`, and `_mm512_kunpackd`.
- Narrowing conversions from 16-bit to 8-bit: truncating `_mm512_cvtepi16_epi8`, `_mm256_cvtepi16_epi8`, `_mm_cvtepi16_epi8` and their mask/maskz forms; signed-saturating `_mm512_cvtsepi16_epi8`, `_mm256_cvtsepi16_epi8`, `_mm_cvtsepi16_epi8` and mask/maskz forms; unsigned-saturating `_mm512_cvtusepi16_epi8`, `_mm256_cvtusepi16_epi8`, `_mm_cvtusepi16_epi8` and mask/maskz forms.
- Extending conversions from 8-bit to 16-bit: signed `_mm512_cvtepi8_epi16` and masked 512/256/128 forms; unsigned `_mm512_cvtepu8_epi16` and masked 512/256/128 forms. The unmasked 256-bit/128-bit base helpers are referenced but not defined in this chunk.
- Byte-lane shifts and align: `_mm512_bslli_epi128`, `_mm512_bsrli_epi128`, `_mm512_alignr_epi8`, and masked/maskz `alignr` forms for 512/256/128 widths.
- Unsafe masked stores for 16-to-8 conversion results: `_mm512_mask_cvtsepi16_storeu_epi8`, `_mm256_mask_cvtsepi16_storeu_epi8`, `_mm_mask_cvtsepi16_storeu_epi8`, `_mm512_mask_cvtepi16_storeu_epi8`, `_mm256_mask_cvtepi16_storeu_epi8`, `_mm_mask_cvtepi16_storeu_epi8`, `_mm512_mask_cvtusepi16_storeu_epi8`, `_mm256_mask_cvtusepi16_storeu_epi8`, and `_mm_mask_cvtusepi16_storeu_epi8`.

Most public functions are annotated with `#[inline]`, `#[target_feature(enable = "...")]`, `#[stable(feature = "stdarch_x86_avx512", since = "1.89")]`, and frequently `#[cfg_attr(test, assert_instr(...))]`. Const-capable APIs also carry `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`. Immediate APIs use `#[rustc_legacy_const_generics(...)]` to preserve the established stdarch call shape.

The chunk also declares private `unsafe extern "C"` bindings to LLVM x86 intrinsics: `vpmulhrsw`, `vpmaddwd`, `vpmaddubsw`, `vpsllw`, `vpsrlw`, `vpsraw`, `vpermi2w*`, `vpermw*`, `vpshufb`, `vpsadbw`, `vdbpsadbw*`, `vpmovswb128`, `vpmovuswb128`, `vpmovswbmem`, and `vpmovuswbmem`. Several declarations support APIs defined in earlier chunks, not only this line range.

## Control Flow

The public intrinsic wrappers are mostly straight-line adapters:

1. Convert `__m512i`, `__m256i`, or `__m128i` values into lane vector views such as `i8x64`, `u8x32`, `i16x16`, or `u16x8`.
2. Execute an LLVM intrinsic, a previously defined Rust intrinsic wrapper, a scalar mask operation, or a portable SIMD operation.
3. Merge results with `src` or zero using `simd_select_bitmask` for mask and maskz forms.
4. Return the architectural vector type via `transmute` or `.as_m*` conversion.

The `test` and `testn` wrappers implement AVX-512 test semantics without direct LLVM calls: they compute `and = a & b`, compare `and` to a zero vector, and return the compare mask. Masked versions call the corresponding masked compare helper.

Mask register helpers are scalar expressions over `u32`/`u64` aliases. Addition uses `wrapping_add`; bitwise helpers use native Rust operators; shifts use `unbounded_shl`/`unbounded_shr` so counts at or beyond the mask width produce zero rather than panicking. `_kortest_mask*_u8` and `_ktest_mask*_u8` are unsafe because they write one status byte through a caller-provided pointer.

The conversion helpers have three implementation styles:

- Truncating 16-to-8 conversions use `simd_cast`, with the 128-bit unmasked form first shuffling eight source `i16` lanes into a 16-lane temporary so the result can be represented as `__m128i`.
- Signed/unsigned saturating 512-bit and 256-bit narrowing use `simd_imin`, `simd_imax`, and `simd_cast`. The 128-bit saturating forms use LLVM mask intrinsics `vpmovswb128`/`vpmovuswb128`.
- 8-to-16 extending conversions use `simd_cast` through signed or unsigned lane views, then apply mask selection for masked forms.

The byte-shift implementations are manually expressed with compile-time `simd_shuffle!` masks. `_mm512_bslli_epi128` and `_mm512_bsrli_epi128` build a 64-byte result from zero plus input bytes, respecting independent 128-bit lanes and returning zero for per-lane bytes shifted out. `_mm512_alignr_epi8` has explicit branches for large immediates: `IMM8 >= 32` returns zero, `IMM8 > 16` turns the operation into an align against zero and `a`, and `IMM8 == 16` returns `a`; otherwise a 64-lane shuffle models per-128-bit-lane `vpalignr` behavior. Masked align wrappers then merge that base result.

The test module has conventional test control flow only. Each `#[simd_test]` creates input vectors, calls an intrinsic, constructs an expected vector or mask, and asserts equality through `assert_eq_m*` helpers or const `assert_eq`. The tests visible in this chunk begin with earlier abs/add/saturating/sub/multiply/min/max/comparison APIs whose implementations are outside or partly outside this chunk.

## State And Data Model

There is no persistent runtime state. The data model is the stdarch mapping between Rust types and x86 AVX-512BW architectural semantics:

- `__m512i`, `__m256i`, and `__m128i` are reinterpreted as typed SIMD vectors only long enough to implement lane operations.
- `__mmask64`, `__mmask32`, `__mmask16`, and `__mmask8` are integer masks where bit positions correspond to SIMD lane positions; lane count determines the expected mask width.
- Masked vector APIs follow the x86 convention that a cleared writemask bit copies from `src`, while a cleared zeromask bit produces a zero lane.
- `movepi*_mask` state extraction tests each source lane's sign bit by ANDing with a sign-bit filter and comparing to that filter.
- `movm_epi*` state expansion creates a vector of all-ones lanes for set mask bits and all-zero lanes for clear mask bits. The all-ones constants are written as bitwise ORs of every bit in an 8-bit or 16-bit lane.
- Mask scalar helpers model k-register ALU behavior in ordinary Rust integer arithmetic. The `kortest` helpers treat all-ones as `0xffffffff` for 32-bit masks and `0xffffffff_ffffffff` for 64-bit masks.
- Masked stores translate a lane mask into an all-ones/all-zero vector mask for `simd_masked_store!(SimdAlign::Unaligned, ...)`. For unsigned stores the raw `*mut i8` address is cast to `*mut u8`, but the memory footprint remains bytes.

The `#[cfg(test)] mod tests` section introduces test-only imports from `stdarch_test`, `crate::core_arch::x86::*`, `crate::hint::black_box`, and `crate::mem`. The visible tests do not add production state.

## Dependencies

This chunk depends on earlier and cross-file stdarch infrastructure:

- Vector aliases and architectural types such as `__m512i`, `__m256i`, `__m128i`, `__mmask*`, `i8x64`, `u8x64`, `i16x32`, `u16x32`, and narrower lane-vector aliases.
- Conversion traits or inherent methods such as `.as_i8x64()`, `.as_u8x32()`, `.as_i16x16()`, `.as_m128i()`, `.as_m256i()`, and `.as_m512i()`.
- Portable SIMD compiler intrinsics/macros: `simd_select_bitmask`, `simd_cast`, `simd_shuffle!`, `simd_imin`, `simd_imax`, `simd_splat`, `simd_masked_store!`, `transmute`, and `ptr::{read, write}`.
- Previously defined x86 wrappers referenced here, including `_mm256_shuffle_epi8`, `_mm_shuffle_epi8`, `_mm*_and_*`, `_mm*_setzero_*`, `_mm*_cmp*_*_mask`, `_mm256_cvtepi8_epi16`, `_mm_cvtepi8_epi16`, `_mm256_cvtepu8_epi16`, `_mm_cvtepu8_epi16`, `_mm256_alignr_epi8`, and `_mm_alignr_epi8`.
- Local LLVM intrinsic declarations in this chunk, several of which are used by functions defined before line 10303.
- Test helpers and macros outside this slice: `#[simd_test]`, `assert_eq_m512i`, `assert_eq_m256i`, `assert_eq_m128i`, and the public intrinsics being tested.

All production APIs require the declared target features. Full-width 512-bit APIs use `avx512bw`; 256-bit and 128-bit AVX-512VL forms use `avx512bw,avx512vl`.

## Risks And Fragility

- The chunk contains many width-specialized variants whose signatures differ only by vector width and mask width. A copy/paste mismatch between `__mmask64`/`__mmask32`/`__mmask16`/`__mmask8` or between lane vector types would compile poorly or silently select the wrong lanes.
- Some `#[cfg_attr(test, assert_instr(...))]` annotations intentionally name a more general instruction than the ideal k-register instruction. For example mask load/store helpers assert `mov` with comments saying they should be `kmov*`, and 128/256 `movepi8_mask` asserts `vpmovmskb` even though the conceptual instruction is `vpmovb2m`. These are deliberate codegen-test accommodations and should not be "fixed" without checking test-shim behavior.
- Unsafe pointer APIs rely on caller validity and alignment rules appropriate to `ptr::read`/`ptr::write` or byte stores. The masked store APIs write only active byte lanes, but still require a valid destination for every lane the mask enables.
- The 128-bit narrowing helpers are subtle because Intel intrinsics return a 128-bit register while only the low 8 or 16 byte lanes are meaningful. The code preserves or zeros high lanes differently depending on truncating vs saturating wrappers; changes here can affect observable high-lane contents in `__m128i`.
- `_mm512_alignr_epi8` handles `IMM8 > 16`, `IMM8 == 16`, and `IMM8 >= 32` manually. Off-by-one mistakes in these branches or in the per-lane shuffle mask would break compatibility with `vpalignr`'s per-128-bit-lane semantics.
- The LLVM `extern "C"` names are stringly linked to backend intrinsics. Renaming or type-changing them can cause backend lowering failures or incorrect instruction selection far from this chunk.
- The test range validates many earlier arithmetic APIs, but the requested chunk ends mid-test-family. A merged report should avoid treating this chunk's tests as complete coverage for comparison intrinsics.

## Unresolved Cross-Chunk References

- The preceding chunk defines the tail of the shufflehi family and many APIs tested in this chunk, including abs/add/sub/saturating/multiply/min/max/comparison variants. Whole-file research must connect these tests to their implementations.
- The requested range begins after the file's imports, type aliases, helper definitions, and many public intrinsics. Those earlier definitions are needed to explain where `simd_select_bitmask`, vector aliases, assertion helpers, and lower-width base intrinsics come from.
- The line range ends while `test_mm256_cmpge_epi8_mask` is open or just beginning, so subsequent comparison tests and the closing of `mod tests` are in later chunks.
- The extern declarations in lines 12769-12822 include intrinsics used by APIs outside this slice, such as multiply/add/permute/shift wrappers from earlier chunks. The merged per-file report should map each declaration to all users across chunks.
- Some referenced unmasked AVX2/SSE conversion and align helpers (`_mm256_cvtepi8_epi16`, `_mm_cvtepu8_epi16`, `_mm_alignr_epi8`, etc.) are defined elsewhere in this file or neighboring architecture modules, so exact delegation boundaries require cross-chunk and cross-file review.
- This worker output intentionally does not update checklist or manifest state; reconciliation belongs to the main research workflow.


### chunk_744ca16edbfb_0004 lines 16108-22274

# Chunk Research: chunk_744ca16edbfb_0004

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86/avx512bw.rs`
Line range: 16108-22274

## Scope

This chunk is entirely inside the `avx512bw.rs` SIMD test module. It begins in the tail of `test_mm256_cmpge_epi8_mask` and then covers a long sequence of `#[simd_test]` functions for AVX-512BW and AVX-512VL intrinsic wrappers. The chunk ends with the closing brace of the test module after tests for masked narrowing stores.

The visible code is validation code, not intrinsic implementation code. It constructs vector and mask inputs, calls public x86/x86_64 intrinsic APIs, and checks scalar masks or vector equality with assertion helpers. Many tests are `const fn`, exercising compile-time evaluability where the intrinsic wrapper supports it; others are ordinary `fn`, usually where the intrinsic or helper path is not const.

## APIs Exercised

Major intrinsic families visible in this chunk:

- Byte/word comparison masks: `_mm{,256,512}_{mask_,}cmpeq_*_mask`, `cmpneq`, generic `cmp`, and the visible tail of `cmpge` for signed/unsigned `epi8`, `epi16`, `epu8`, and `epu16`.
- Reductions for 128-bit and 256-bit byte/word vectors: `reduce_add`, `reduce_and`, `reduce_mul`, `reduce_max`, `reduce_min`, and `reduce_or`, with masked variants.
- Unaligned loads and stores: `_mm{,256,512}_loadu_epi8/epi16`, `_mm{,256,512}_storeu_epi8/epi16`, plus mask, maskz, and mask-store forms.
- Arithmetic and packing: `madd_epi16`, `maddubs_epi16`, signed saturating `packs_*`, unsigned saturating `packus_*`, and average `avg_epu8/epu16`.
- Word shifts: scalar-count, immediate-count, and per-lane-count `sll/slli/sllv`, `srl/srli/srlv`, and `sra/srai/srav` for `epi16`, including mask and maskz variants.
- Permute, blend, broadcast, unpack, move, set, shuffle, align, and lane-byte shift operations: `permutex2var_epi16`, `permutexvar_epi16`, `mask_blend`, `broadcastw/broadcastb`, `unpackhi/unpacklo`, `mask_mov`, `mask_set1`, `shufflelo/shufflehi`, `shuffle_epi8`, `bslli/bsrli`, and `alignr`.
- Mask/test and mask register helpers: `test/testn` byte/word mask intrinsics, `_store_mask32/64`, `_load_mask32/64`, `movepi*_mask`, `movm_epi*`, `_cvtmask32_u32`, `_cvtu32_mask32`, k-register boolean/arithmetic helpers (`kadd`, `kand`, `knot`, `kandn`, `kor`, `kxor`, `kxnor`), `kortest*`, `ktest*`, `kshiftli/kshiftri`, and `kunpackw/kunpackd`.
- Conversion and narrowing: `cvtepi16_epi8`, saturating signed `cvtsepi16_epi8`, saturating unsigned `cvtusepi16_epi8`, `cvtepi8_epi16`, `cvtepu8_epi16`, and masked store variants that narrow `epi16` to `epi8`.
- Sum-of-absolute-differences: `sad_epu8` and `dbsad_epu8` with mask and maskz forms.

The tests also use mask types `__mmask8`, `__mmask16`, `__mmask32`, and `__mmask64`, vector constructors such as `_mm512_set1_epi16`, `_mm256_set_epi8`, `_mm_setzero_si128`, and assertion helpers `assert_eq_m128i`, `assert_eq_m256i`, and `assert_eq_m512i`.

## Control Flow

Each test has a simple straight-line shape:

1. Build input vectors, masks, immediates, or memory buffers.
2. Call one intrinsic under the CPU feature set declared by `#[simd_test(enable = "...")]`.
3. Build the expected scalar or vector result.
4. Assert equality.

Masked tests consistently check inactive lanes by passing a zero mask and expecting either the passthrough `src` value for `mask` forms or zeros for `maskz` forms. Full-mask tests then verify the active operation. Immediate-control intrinsics use const generic immediates such as `_MM_CMPINT_LT`, shuffle controls like `0b00_01_01_11`, and byte-align counts such as `14`.

The only unsafe control-flow-relevant operations are local memory load/store tests. They call unsafe pointer APIs (`loadu`, `storeu`, masked load/store, mask load/store, and narrowing store intrinsics) on stack arrays or local vector storage, then immediately compare the resulting memory/vector content.

## State And Data Effects

- Most tests are pure local computations over SIMD vector values and integer masks.
- Masked load/store tests mutate local arrays or local vector variables through raw pointers. They intentionally leave inactive lanes at sentinel values such as `42` or `0`.
- Mask helper tests mutate small local flag outputs through `&mut u8` for `_kortest_mask*_u8` and `_ktest_mask*_u8`.
- Narrowing store tests write to local `__m128i` or `__m256i` storage via `*mut i8` casts and then compare the stored bytes.
- There is no global state, persistent state, heap allocation, I/O, or cross-test dependency visible in this chunk.

## Dependencies

- The chunk depends on the surrounding `avx512bw.rs` test module for imports, target gating, and helper definitions. The start of the module and earlier tests are outside this range.
- `#[simd_test(enable = "avx512bw")]` and `#[simd_test(enable = "avx512bw,avx512vl")]` come from the stdarch test infrastructure and provide CPU-feature gating for test execution.
- Assertion helpers `assert_eq_m128i`, `assert_eq_m256i`, and `assert_eq_m512i` are defined elsewhere in the test support code or earlier in the file.
- Intrinsic functions under test are defined earlier in `avx512bw.rs` or in sibling x86 modules re-exported into this module.
- The unsafe pointer tests rely on Rust pointer validity and layout compatibility for local arrays/vector storage, plus the intrinsic contracts for unaligned loads/stores.
- Some tests call `black_box(p)` to keep load pointers from being optimized away; the `black_box` import is outside the chunk.

## Risks And Invariants

- Lane ordering is the main correctness risk. Expected vectors use `_mm*_set_epi*` argument order, which is reverse of increasing memory order; several tests deliberately prove this mapping for load/store, unpack, shuffle, align, and conversion operations.
- Mask width must match lane count: 8 lanes for 128-bit `epi16`, 16 for 128-bit `epi8` or 256-bit `epi16`, 32 for 512-bit `epi16` or 256-bit `epi8`, and 64 for 512-bit `epi8`. A wrong mask type or literal width can silently test the wrong lanes.
- Mask semantics must distinguish merge forms from zeroing forms. The tests use zero masks to assert passthrough for `_mask_` functions and zero output for `_maskz_` functions.
- Immediate operands are compile-time constants and must remain within the intrinsic contract. Shift tests intentionally include boundary counts for k-mask shifts, including counts equal to or greater than mask width.
- Saturating conversions and packs depend on signedness. The tests use `i16::MAX`, `i16::MIN`, `i8::MAX`, and `u8::MAX as i8` to catch signed-vs-unsigned saturation mistakes.
- Several tests for variable right shifts use small positive inputs where the expected result is zero or two; these check basic semantics but do not cover negative arithmetic-shift sign extension in this chunk.
- The chunk contains at least one suspicious test pattern: `test_mm512_mask_maddubs_epi16`, `test_mm256_mask_maddubs_epi16`, and `test_mm_mask_maddubs_epi16` call `_mm*_mask_add_epi16` for the nonzero-mask case after first calling `_mm*_mask_maddubs_epi16` with a zero mask. This may be intentional reuse to validate mask merge layout, or it may be a copy/paste issue that leaves masked `maddubs` active-lane behavior under-tested.
- Another visible oddity is a byte-mask literal in `test_mm512_maskz_avg_epu8` with uneven underscore grouping (`000000000` and `0000000`). Rust accepts binary literals with arbitrary separators, but this shape is easy to misread during maintenance.
- This line range starts mid-test and ends at the module close, so standalone parsing of only the chunk text would fail at the beginning.

## Unresolved Cross-Chunk References

- The full body and name of the test that begins before line 16108 are outside this chunk; only its final statements for `_mm256_cmpge_epi8_mask` are visible.
- The intrinsic implementations being tested are outside this chunk, mostly earlier in the same source file.
- The test module setup, imports, feature-test macro definitions, and assertion helper implementations are outside this chunk.
- Earlier and later chunks are needed to determine whether every intrinsic family has complete unmasked, masked, and maskz coverage across all vector widths.
- The source of truth for const-vs-non-const test choice is not visible here; some tests are `fn` rather than `const fn` without local explanation.

