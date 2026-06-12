# Research: sources/rust/library/stdarch/crates/core_arch/src/x86_64/avx512f.rs

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_cdd9786b930f_0001: lines 1-6778
- chunk_74089288939e_0002: lines 6779-13198

## Synthesized Findings

### chunk_cdd9786b930f_0001 lines 1-6778

# Chunk Research: chunk_cdd9786b930f_0001

Source: `sources/rust/library/stdarch/crates/core_arch/src/x86_64/avx512f.rs`
Line range: 1-6778

## Scope

This chunk contains the opening imports, a compact set of exported AVX-512F x86_64 scalar 64-bit conversion intrinsics, their LLVM intrinsic declarations, and the first large portion of the file-local `#[cfg(test)] mod tests`. The implementation code in this span is concentrated in lines 1-557; lines 559-6778 are tests for many AVX-512F and AVX-512VL intrinsic families, including APIs whose definitions are outside this chunk.

## APIs And Symbols

### Public conversion APIs defined in this chunk

All public functions here are `#[target_feature(enable = "avx512f")]`, stable under `stdarch_x86_avx512` since 1.89, and have `#[cfg_attr(test, assert_instr(...))]` instruction checks.

- Scalar floating-point to signed 64-bit integer conversions:
  `_mm_cvtsd_i64`, `_mm_cvtss_i64`, `_mm_cvttsd_i64`, `_mm_cvttss_i64`, plus rounded aliases `_mm_cvt_roundsd_si64`, `_mm_cvt_roundsd_i64`, `_mm_cvt_roundss_si64`, `_mm_cvt_roundss_i64`, `_mm_cvtt_roundsd_si64`, `_mm_cvtt_roundsd_i64`, `_mm_cvtt_roundss_i64`, `_mm_cvtt_roundss_si64`.
- Scalar floating-point to unsigned 64-bit integer conversions:
  `_mm_cvtss_u64`, `_mm_cvtsd_u64`, `_mm_cvttsd_u64`, `_mm_cvttss_u64`, plus rounded/truncating forms `_mm_cvt_roundsd_u64`, `_mm_cvt_roundss_u64`, `_mm_cvtt_roundsd_u64`, `_mm_cvtt_roundss_u64`.
- Signed/unsigned 64-bit integer to scalar floating-point insertion:
  `_mm_cvti64_ss`, `_mm_cvti64_sd`, `_mm_cvtu64_ss`, `_mm_cvtu64_sd`, plus explicit-rounding forms `_mm_cvt_roundi64_sd`, `_mm_cvt_roundsi64_sd`, `_mm_cvt_roundi64_ss`, `_mm_cvt_roundsi64_ss`, `_mm_cvt_roundu64_sd`, `_mm_cvt_roundu64_ss`.

### Private LLVM bindings

Lines 529-557 declare `unsafe extern "C"` bindings with `#[allow(improper_ctypes)]` for the LLVM AVX-512 conversion intrinsics:

- `llvm.x86.avx512.vcvtss2si64`, `vcvtss2usi64`, `vcvtsd2si64`, `vcvtsd2usi64`.
- `llvm.x86.avx512.cvtsi2ss64`, `cvtsi2sd64`, `cvtusi642ss`, `cvtusi642sd`.
- `llvm.x86.avx512.cvttss2si64`, `cvttss2usi64`, `cvttsd2si64`, `cvttsd2usi64`.

These are used only inside safe public wrappers in this chunk.

### Test-only APIs exercised in this chunk

The test module starts at line 559 and exercises a broad AVX-512F surface. The tested API groups include:

- 64-bit integer and double-precision absolute value, masked move, add/sub, multiply, divide, min/max, and sqrt families.
- FMA double-precision families: `fmadd`, `fmsub`, `fmaddsub`, `fmsubadd`, `fnmadd`, `fnmsub`, with normal, `mask`, `maskz`, and `mask3` variants.
- Approximation and floating-point transform families: `rcp14`, `rsqrt14`, `getexp`, `roundscale`, `scalef`, `fixupimm`, `getmant`, and their rounded 512-bit forms.
- Ternary logic on 64-bit integer lanes.
- Floating-point and integer conversion families between packed `pd`, `ps`, `epi8/16/32/64`, and `epu8/16/32/64`, including saturating signed/unsigned narrowing variants.
- 512-bit constructors: `_mm512_setzero_pd`, `_mm512_set1_epi64`, `_mm512_set1_pd`, `_mm512_set4_epi64`, `_mm512_set4_pd`, `_mm512_setr4_epi64`, `_mm512_setr4_pd`.
- Double-precision comparison mask families: named comparisons such as `cmplt`, `cmpnlt`, `cmple`, `cmpnle`, `cmpeq`, `cmpneq`, generic `_mm*_cmp_pd_mask`, rounded compare forms, ordered/unordered NaN comparisons, and unsigned 64-bit `<`/`>` mask comparisons near the chunk boundary.

## Control Flow

The public wrappers are straight-line functions. Most conversion wrappers:

- Convert public vector newtypes to internal SIMD vectors with `.as_f32x4()` or `.as_f64x2()`.
- Validate const generic immediates with `static_assert_rounding!(ROUNDING)` or `static_assert_sae!(SAE)` where applicable.
- Call a single LLVM intrinsic.
- `transmute` intrinsic vector results back to public `__m128`/`__m128d` wrappers when the intrinsic returns `f32x4`/`f64x2`.

Four integer-to-floating scalar insertion wrappers are `pub const fn` and avoid LLVM calls: they cast `i64`/`u64` to `f32`/`f64` and insert lane 0 using `simd_insert!`, preserving the other source lanes.

The test control flow is simple and repetitive:

- Construct source vectors and expected vectors with `_mm*set*` helpers.
- Call one intrinsic under `#[simd_test(enable = "...")]`.
- Check full vector equality with `assert_eq_m512*`, `assert_eq_m256*`, `assert_eq_m128*`, or mask equality with `assert_eq!`.
- For mask variants, tests usually cover a zero mask preserving `src` or producing zeros, and an all/partial mask selecting active lanes.

## State And Data

There is no persistent runtime state in the implementation. State is limited to local vectors, masks, scalar inputs, and immediate const generics.

Important data conventions visible in tests:

- Masks are integer bitfields where low bits correspond to active low lanes; expected masks are written as binary literals.
- `mask` variants preserve `src` in inactive lanes; `maskz` variants zero inactive lanes; `mask3` variants use the third operand as the inactive-lane source.
- Several tests intentionally use overflow and boundary values (`i64::MIN`, `i64::MAX`, `u64::MAX as i64`, infinities, NaNs) to lock down wrapping, saturation, unordered comparison, and FP exception-adjacent behavior.
- Rounding and SAE behavior is encoded through const immediates such as `_MM_FROUND_CUR_DIRECTION`, `_MM_FROUND_TO_NEAREST_INT | _MM_FROUND_NO_EXC`, `_CMP_LT_OQ`, `_MM_MANT_NORM_1_2`, and `_MM_MANT_SIGN_SRC`.

## Dependencies

Implementation dependencies:

- `crate::core_arch::{simd::*, x86::*, x86_64::*}` for SIMD vector types, public intrinsic types, helper macros, constants, and already-defined x86/x86_64 intrinsics.
- `crate::mem::transmute` for converting internal SIMD vector return values to public vector newtypes.
- LLVM x86 AVX-512 intrinsic symbols declared in the local extern block.
- `static_assert_rounding!`, `static_assert_sae!`, and `simd_insert!` macros from imported architecture support modules.

Test dependencies:

- `stdarch_test::assert_instr` for instruction checking on public wrappers.
- `stdarch_test::simd_test` for target-feature-gated tests.
- `crate::core_arch::assert_eq_const as assert_eq` and vector equality helpers such as `assert_eq_m512d`, `assert_eq_m512i`, `assert_eq_m256d`, `assert_eq_m256i`, `assert_eq_m128d`, and `assert_eq_m128i`.
- Many AVX-512F/AVX-512VL intrinsic definitions exercised by tests are not defined in this chunk; they must come from earlier/later generated sections or included modules in the same `core_arch` tree.

## Risks And Invariants

- The `unsafe extern "C"` LLVM bindings are signature-sensitive. A mismatch in vector type, scalar type, or immediate semantics would compile but lower incorrectly.
- The rounded conversion wrappers rely on compile-time immediate validation. Any gap in `static_assert_rounding!` or `static_assert_sae!` would expose invalid LLVM/immediate combinations.
- `_mm_cvti64_*` and `_mm_cvtu64_*` const wrappers implement conversion via Rust casts plus lane insertion, not via the LLVM intrinsic path. This is intentionally const-friendly but must keep matching hardware conversion and lane-preservation semantics.
- `_mm_cvt_roundi64_*` and `_mm_cvt_roundsi64_*` are duplicate aliases over the same signed conversion intrinsics; consistency matters for Intel intrinsic compatibility.
- Several tests compare exact floating-point approximation outputs for `rcp14`/`rsqrt14`. These expected values are tightly coupled to target lowering and may be brittle across backend changes.
- Tests use NaNs and unordered comparison masks, so predicate constants and lane ordering must remain exact.
- The test module imports `black_box`, but no use is visible in this chunk. It may be used later in the same module outside this range.

## Unresolved Cross-Chunk References

- The file-level implementation for most APIs tested after line 559 is outside this chunk. This span should be merged with neighboring chunks to connect tests to their actual definitions.
- The `mod tests` block remains open at line 6778 and continues in the next chunk.
- The requested range ends inside `test_mm512_mask_cmpgt_epu64_mask`: lines 6775-6778 include only the test header and setup. The actual call and assertion are on following lines outside this chunk.
- Follow-on tests for `_mm256_cmpgt_epu64_mask`, `_mm256_mask_cmpgt_epu64_mask`, `_mm_cmpgt_epu64_mask`, and `_mm_mask_cmpgt_epu64_mask` begin after the boundary and are not covered here except as likely continuations of the unsigned 64-bit comparison group.


### chunk_74089288939e_0002 lines 6779-13198

# Chunk Research: chunk_74089288939e_0002

Source path: `sources/rust/library/stdarch/crates/core_arch/src/x86_64/avx512f.rs`
Line range: 6779-13198

## Scope

This chunk is the tail of the x86_64 AVX-512F `avx512f.rs` test module. It starts inside the body of `test_mm512_mask_cmpgt_epu64_mask`, continues through 610 complete `#[simd_test]` test functions, and ends with the final closing brace of `mod tests` and the file. It does not define public intrinsics, type aliases, macros, or extern declarations; it exercises APIs defined earlier in this file and imported from the shared x86/stdarch support modules.

The visible tests cover 64-bit integer comparison masks, gather/scatter, 64-bit rotates and shifts, 64-bit/f64 permutations and lane movement, casts, broadcasts, blends, unpacking, bitwise operations, reductions, extract/compress/expand, 64-bit memory access, bit-test masks, masked scalar set helpers, and scalar i64/u64 conversion wrappers.

## APIs Exercised

The chunk exercises unsigned and signed 64-bit compare-mask APIs across 512-bit, 256-bit, and 128-bit widths:

- Unsigned `_epu64` comparisons: `cmpgt`, `cmple`, `cmpge`, `cmpeq`, `cmpneq`, and generic `cmp_epu64_mask` forms, including masked variants.
- Signed `_epi64` comparisons: `cmplt`, `cmpgt`, `cmple`, `cmpge`, `cmpeq`, `cmpneq`, and generic `cmp_epi64_mask` forms, including masked variants.
- The first visible lines are the tail of `_mm512_mask_cmpgt_epu64_mask`; the matching function signature and test attribute are immediately before this chunk.

Gather/scatter tests cover 512-bit base AVX-512F forms and AVX-512VL 128/256-bit forms:

- 512-bit gather/scatter: `_mm512_i32gather_pd`, `_mm512_mask_i32gather_pd`, `_mm512_i64gather_pd`, `_mm512_mask_i64gather_pd`, `_mm512_i64gather_ps`, `_mm512_mask_i64gather_ps`, and integer variants for `epi64`/`epi32`.
- Low-offset 512-bit gather/scatter aliases: `_mm512_i32logather_epi64`, `_mm512_i32logather_pd`, `_mm512_i32loscatter_epi64`, `_mm512_i32loscatter_pd`, with masked forms.
- AVX-512VL gather APIs such as `_mm_mmask_i32gather_epi32`, `_mm256_mmask_i64gather_pd`, and related `i32`/`i64` offset plus `epi32`/`epi64`/`ps`/`pd` combinations.
- AVX-512VL scatter APIs such as `_mm_i32scatter_epi32`, `_mm_mask_i64scatter_ps`, `_mm256_i32scatter_pd`, and their masked counterparts.

The chunk tests 64-bit lane arithmetic movement and bit manipulation:

- Immediate rotates/shifts: `_mm512_rol_epi64`, `_mm512_ror_epi64`, `_mm512_slli_epi64`, `_mm512_srli_epi64`, `_mm512_srai_epi64`, plus mask and maskz forms and 128/256-bit AVX-512VL variants where present.
- Variable/count shifts and rotates: `rolv`, `rorv`, `sllv`, `srlv`, `srav`, and scalar-count `sll`, `srl`, `sra` families.
- Permute/shuffle APIs: `_mm512_permute_pd`, `_mm512_permutex_epi64`, `_mm512_permutex_pd`, variable-index permute/permutex forms, two-source `permutex2var` and `mask2` variants, `_mm*_shuffle_pd`, `_mm*_shuffle_i64x2`, and `_mm*_shuffle_f64x2`.
- Duplicate, insert, extract, cast, broadcast, blend, unpack, align, bitwise, and reduction APIs for `epi64`, `pd`, or `si512`.

The later tests exercise memory, mask, compression, expansion, and scalar conversion helpers:

- Load/store: `_mm512_loadu_epi64`, `_mm256_loadu_epi64`, `_mm_loadu_epi64`, aligned `_mm*_load_epi64`, `_mm*_store_epi64`, `_mm*_storeu_epi64`, plus `_mm512_load_pd`/`_mm512_store_pd`.
- Narrowing stores from i64 lanes: `_mm*_mask_cvtepi64_storeu_epi16`, `_mm*_mask_cvtsepi64_storeu_epi16`, `_mm*_mask_cvtusepi64_storeu_epi16`, and corresponding `epi8`/`epi32` destinations.
- Compress/expand: masked and maskz forms for `epi64` and `pd` at 512/256/128-bit widths.
- Test masks: `_mm*_test_epi64_mask`, `_mm*_mask_test_epi64_mask`, `_mm*_testn_epi64_mask`, and `_mm*_mask_testn_epi64_mask`.
- Masked scalar set: `_mm512_mask_set1_epi64`, `_mm512_maskz_set1_epi64`, and 256/128-bit variants.
- Scalar conversion wrappers: `_mm_cvtsd_i64`, `_mm_cvtss_i64`, `_mm_cvti64_ss`, `_mm_cvti64_sd`, `_mm_cvtsd_u64`, `_mm_cvtss_u64`, truncating `cvtt*` variants, and rounding-controlled i64/u64 single/double conversion forms.

## Control Flow

There is no production control flow in this chunk. Each test is an independent straight-line harness:

1. Build local input vectors, masks, arrays, pointers, or scalar operands.
2. Call one intrinsic or a small family of equivalent intrinsic wrappers.
3. Construct the expected scalar, vector, array, or mask result.
4. Compare with `assert_eq!`, `assert_eq_m128*`, `assert_eq_m256*`, `assert_eq_m512*`, or array equality.

The most common mask-control pattern is repeated throughout: zero masks preserve `src` for `_mask_` forms, zero lanes for `_maskz_` forms, and full masks match the unmasked intrinsic. Partial masks use low-lane and mixed bit patterns such as `0b01111010`, `0b00001111`, and `0b11111111` to check lane-to-mask-bit mapping.

The gather/scatter tests introduce side-effecting control through memory. Gather tests create local arrays and use vector offsets plus scale immediates to load selected elements. Scatter tests initialize output arrays, write through raw byte pointers, and compare the resulting arrays. Masked scatter tests rely on the mask to leave inactive array elements unchanged.

The immediate-control tests pass const generic immediates for rotations, shifts, shuffles, align, extract, insert, rounding, and comparison selectors. The visible code does not branch on those immediates; the compile-time dispatch and intrinsic lowering are in definitions outside this chunk.

## State And Data Effects

The chunk has no module-level mutable state. All state is local test data:

- SIMD values are constructed with `_mm*set*`, `_mm*setr*`, splat, zero, undefined, cast, and load helpers.
- Mask values are local `__mmask8`-sized bit patterns for 64-bit/f64 lane operations and ordinary scalar integers in assertions.
- Gather/scatter tests use stack arrays as backing memory. Gather reads through raw pointers; scatter mutates local arrays through raw pointers cast to `*const u8` or `*mut u8`.
- Store and narrowing-store tests mutate local vector variables or smaller vector buffers via raw pointers to element types such as `*mut i64`, `*mut f64`, `*mut i32`, `*mut i16`, or `*mut i8`.
- Floating-point scalar conversion tests depend on rounding mode constants such as `_MM_FROUND_TO_ZERO`, `_MM_FROUND_NO_EXC`, and `_MM_FROUND_CUR_DIRECTION`; some tests expect saturating or architectural indefinite results such as `u64::MAX` when converting negative/out-of-range values to unsigned integers.

Several tests are `const fn`, especially pure vector construction, comparison, rotate/shift, cast, memory-layout, and mask tests. Non-const `fn` tests are used where runtime-only intrinsics, raw memory effects, gathers/scatters, reductions over floating-point values, compression/expansion, or conversion behavior are exercised.

## Dependencies

This chunk depends on test-module context opened earlier in the file:

- `stdarch_test::simd_test` provides the target-feature-gated test attribute.
- The surrounding `mod tests` imports AVX-512F/AVX-512VL intrinsics, vector types, mask types, constants, and assertion helpers from stdarch/core_arch modules.
- Assertion helpers such as `assert_eq_m512i`, `assert_eq_m512d`, `assert_eq_m256i`, `assert_eq_m256d`, `assert_eq_m128i`, `assert_eq_m128d`, and `assert_eq_m128` are defined outside this requested range.
- `black_box` is used in aligned load tests to keep pointers observable to the optimizer.
- All called intrinsic wrappers and their `#[target_feature]`, `#[stable]`, const-generic, and LLVM-intrinsic implementations are earlier in this file or in shared x86 modules.
- AVX-512VL is required for many 128-bit and 256-bit tests; AVX-512F alone is used for the 512-bit-only tests and scalar conversion wrappers.

The tests also rely on Rust SIMD newtype layout and lane ordering conventions: `_mm*_set*` argument order is high-to-low, `_mm*_setr*` is low-to-high, low mask bits correspond to low lanes, and cast APIs reinterpret bits rather than numerically convert values.

## Risks And Invariants

- The chunk starts mid-test. Any merged file-level report must include the preceding lines to capture the full `test_mm512_mask_cmpgt_epu64_mask` signature and `#[simd_test]` attribute.
- Lane ordering is a dominant invariant. Many expected vectors use reversed argument order or setr order, and an apparently small reorder can invert the intended result.
- Mask width and bit-to-lane mapping are critical. These tests mainly exercise `__mmask8` semantics for 64-bit/f64 lanes, with AVX-512VL narrowing to four or two active lanes.
- Gather/scatter tests rely on valid local arrays, raw pointer casts, scale immediates, and offset vectors. A bug in scale handling or element-size assumptions can still compile while reading/writing the wrong element.
- Store tests write through raw pointers into vector-typed locals or smaller buffers. They verify layout-sensitive behavior and depend on the public vector wrappers' memory representation.
- Narrowing conversion store tests cover signed and unsigned saturation/truncation behavior using edge values such as `i64::MAX`; these are sensitive to exact hardware intrinsic semantics.
- Floating-point reduction and scalar conversion tests use exact expected results for selected values. They are not exhaustive for NaN, infinity, all rounding modes, or every overflow boundary.
- Immediate-controlled operations use representative constants, not exhaustive immediate spaces. This leaves room for wrong decoding of untested shuffle/permute/align/rounding bits.
- Cast tests must be read as bit reinterpretation or vector-width extension/truncation tests, not numeric conversion tests.
- Some APIs tested here are aliases or wrappers over shared x86 implementation code. A passing x86_64 test may validate the public ABI surface without proving an independent backend implementation.

## Unresolved Cross-Chunk References

- The beginning of `test_mm512_mask_cmpgt_epu64_mask` is before line 6779 and is required to see its annotation and setup statements.
- The opening of `mod tests`, imports, and assertion-helper definitions are before this chunk.
- Public intrinsic definitions for all tested APIs are outside this range, mostly earlier in `sources/rust/library/stdarch/crates/core_arch/src/x86_64/avx512f.rs` or in related x86 modules.
- Constification macros, SIMD helper macros, vector newtype definitions, and LLVM extern declarations are outside this chunk.
- Earlier tests in the same module cover preceding f32/f64, i32, and early u64 comparison families; this chunk only captures the tail portion from the middle of one u64 comparison test onward.
- This chunk closes the file at line 13198, so there is no later local code, but final per-file synthesis still requires merging this report with earlier chunks for the same source file.

