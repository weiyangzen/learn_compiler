# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/avx.rs

## Purpose

This file implements Rust's x86 AVX intrinsic surface for `core_arch`. It exposes Intel-style `_mm*` and `_mm256*` functions for 128-bit and 256-bit AVX operations, with Rust signatures over `__m128`, `__m128d`, `__m128i`, `__m256`, `__m256d`, and `__m256i`. The file is primarily a binding and semantic adapter layer: each public intrinsic is gated with `#[target_feature(enable = "avx")]`, documents the corresponding Intel intrinsic, and lowers either to Rust portable SIMD operations, explicit LLVM x86 intrinsic declarations, direct memory operations, or small inline assembly sequences for streaming stores.

Although the source lives in `stdarch`, it is important for compiler learning because it shows how Rust's architecture-specific intrinsic APIs encode instruction availability, immediate operands, vector layout, const-evaluable behavior, and test-time codegen expectations.

## Important APIs and Data Structures

- Public AVX arithmetic and logical APIs include `_mm256_add_pd`, `_mm256_add_ps`, `_mm256_sub_*`, `_mm256_mul_*`, `_mm256_div_*`, `_mm256_sqrt_*`, `_mm256_min_*`, `_mm256_max_*`, `_mm256_and_*`, `_mm256_or_*`, `_mm256_xor_*`, and `_mm256_andnot_*`.
- Shuffle, blend, permute, extract, and insert APIs include `_mm256_shuffle_pd`, `_mm256_shuffle_ps`, `_mm256_blend_*`, `_mm256_blendv_*`, `_mm256_permute*`, `_mm256_extractf128_*`, `_mm256_insertf128_*`, and element insert/extract helpers.
- Comparison support is represented by constants `_CMP_EQ_OQ` through `_CMP_TRUE_US`, plus comparison intrinsics such as `_mm_cmp_pd`, `_mm256_cmp_pd`, `_mm_cmp_ps`, `_mm256_cmp_ps`, `_mm_cmp_sd`, and `_mm_cmp_ss`.
- Conversion APIs include integer/float conversions such as `_mm256_cvtepi32_pd`, `_mm256_cvtepi32_ps`, `_mm256_cvtpd_ps`, `_mm256_cvtps_epi32`, `_mm256_cvtps_pd`, `_mm256_cvttpd_epi32`, `_mm256_cvtpd_epi32`, `_mm256_cvttps_epi32`, `_mm256_cvtsd_f64`, and `_mm256_cvtss_f32`.
- Memory APIs include aligned and unaligned loads/stores (`_mm256_load_*`, `_mm256_store_*`, `_mm256_loadu_*`, `_mm256_storeu_*`), masked loads/stores, dual-128-bit load/store helpers, `_mm256_lddqu_si256`, and non-temporal stream stores.
- Constructor and cast APIs include `_mm256_set*`, `_mm256_setr*`, `_mm256_set1*`, `_mm256_setzero_*`, `_mm256_undefined_*`, `_mm256_cast*`, `_mm256_zext*`, `_mm256_set_m128*`, and `_mm256_setr_m128*`.
- The vector data structures themselves are imported from `crate::core_arch::x86::*`, with lane-level helper vectors such as `f32x8`, `f64x4`, `i8x32`, `i16x16`, `i32x8`, `i64x4`, `u32x8`, and `u64x4` imported through `crate::core_arch::simd::*`.
- Implementation relies on SIMD helper macros and intrinsics such as `simd_add`, `simd_sub`, `simd_mul`, `simd_div`, `simd_shuffle!`, `simd_insert!`, `simd_extract!`, `simd_bitmask`, `simd_reduce_or`, `simd_lt`, `simd_and`, `simd_or`, and `simd_xor`.
- Many immediate-taking APIs use const generics plus `#[rustc_legacy_const_generics]` and `static_assert_uimm_bits!` to enforce Intel immediate-width constraints at compile time.

## Control Flow

Most public functions are straight-line wrappers with no dynamic branching. The control flow pattern is:

1. The Rust intrinsic is exposed as `pub fn`, `pub const fn`, or `pub const unsafe fn`.
2. `#[target_feature(enable = "avx")]` ties the call to AVX-capable code generation.
3. Test-only `#[cfg_attr(test, assert_instr(...))]` records the expected instruction mnemonic when instruction checking is feasible.
4. Immediate operands are validated with `static_assert_uimm_bits!` for shuffle, blend, permute, extract, insert, rounding, dot-product, and comparison operations.
5. The implementation either calls a SIMD primitive, builds a lane shuffle mask, performs a bit reinterpretation through `transmute` or `.as_*` vector views, calls a declared LLVM intrinsic, performs pointer reads/writes, or emits inline assembly.

Several families have notable internal flow:

- Bitwise float operations reinterpret floating vectors as integer lane vectors, apply integer bit operations, then transmute back to the floating type. This avoids treating float values numerically when the Intel intrinsic is bitwise.
- Shuffle and permute operations encode Intel immediate semantics as compile-time `simd_shuffle!` index arrays. Some, such as `_mm256_permute2f128_si256`, use small local `const fn` helpers to compute source lane indexes and zeroing behavior from `IMM8`.
- `_mm256_addsub_*`, horizontal add/sub, unpack, blend, and lane-construction functions are implemented as combinations of SIMD arithmetic and shuffle masks that preserve 128-bit lane semantics where required by AVX.
- Some test instructions cannot be represented as const portable SIMD, so variants such as `testnzc`, `vtest*`, `round*`, approximate reciprocal, and min/max use linked LLVM x86 intrinsics.
- Stream stores use `crate::arch::asm!` with the `vps!` macro to force `vmovntdq`, `vmovntpd`, or `vmovntps`, because comments note LLVM IR is not precise enough for those operations.

## Dependencies

- Internal Rust architecture modules: `crate::core_arch::{simd::*, x86::*}` provide vector types, conversion helpers, and neighboring SSE/SSE2 helpers used by AVX implementations.
- Internal SIMD intrinsics: `crate::intrinsics::simd::*` supplies low-level SIMD arithmetic, comparison, shuffle, insert, extract, bitmask, and reduction primitives.
- Core memory and pointer modules: `mem` and `ptr` are used for zero initialization, reinterpretation-sized copies, unaligned memory access, and address construction.
- LLVM x86 intrinsics are declared in an `unsafe extern "C"` block with `#[link_name = "..."]`; these include AVX rounding, comparison, conversion, vzero, permute, lddqu, reciprocal, test, min, and max operations.
- Inline assembly depends on `crate::arch::asm!` and the local architecture `vps!` formatting macro for vector store mnemonics.
- Test-only dependencies include `stdarch_test::assert_instr`, `stdarch_test::simd_test`, `crate::core_arch::assert_eq_const`, `crate::hint::black_box`, and vector equality helpers available from the x86 test support imports.

## Integration Points

- The file is part of the x86 `core_arch` public intrinsic module and is consumed through `core::arch::x86` or `std::arch::x86` style APIs when AVX is enabled or calls are placed in AVX-targeted functions.
- It integrates with Rust's target-feature model: callers must ensure AVX availability through compile-time target features, `#[target_feature]`, or runtime dispatch before invoking these intrinsics.
- It integrates with the Rust compiler's const-evaluation work through many `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]` annotations, allowing selected intrinsics to become const-callable under the unstable feature.
- It bridges Intel intrinsic names and semantics to Rust vector types while preserving expected instruction selection through `assert_instr` where possible.
- The 256-bit APIs frequently reuse 128-bit helpers from neighboring x86/SSE modules, for example casts, lower-half extraction, unaligned 128-bit loads/stores, and set helpers.
- The test module is embedded in the same file and acts both as behavioral documentation and as codegen verification for the standard library architecture intrinsic test harness.

## Risks

- Safety risks are concentrated in memory intrinsics: aligned loads/stores require 32-byte alignment, unsafe pointer arguments must be valid for the full vector width, and unaligned helpers still require valid non-overlapping memory for copies and writes.
- Immediate encoding is subtle. Incorrect masks in shuffle, blend, extract, insert, or permute functions would silently produce wrong lane ordering while still compiling and often still emitting a plausible AVX instruction.
- Floating-point min/max and comparisons have edge cases around NaN and signed zero. The tests explicitly cover some min/max signed-zero and NaN behavior, indicating this is a known semantic risk.
- "Undefined" AVX constructors are represented with valid but indeterminate-by-contract values, typically `mem::zeroed()`. This is intentionally not `MaybeUninit`; callers and maintainers must not reinterpret the Intel word "undefined" as Rust undefined behavior.
- Bitwise operations over floating vectors depend on exact transmute/vector-layout assumptions. Any change to vector representation helpers would have broad impact.
- Codegen assertions include comments and FIXME notes where LLVM emits a related but not exact mnemonic, such as integer load/store forms checked as `vmovaps`/`vmovups` and disabled checks for scalar moves. These are residual test precision risks rather than necessarily behavior bugs.
- Inline assembly stream stores are architecture- and syntax-sensitive; they preserve flags and avoid stack use, but still rely on correct pointer alignment and non-temporal store semantics expected by the CPU.
- AVX/SSE transition functions `_mm256_zeroall` and `_mm256_zeroupper` affect architectural vector state and are observable for performance-sensitive integration, even though they do not return data.

## Test and Build Signals

- The file contains an embedded `#[cfg(test)] mod tests` with 184 `#[simd_test(enable = "avx")]` test functions.
- Tests cover arithmetic, bitwise operations, shuffles, blends, comparisons, conversions, extraction/insertion, zeroing, permutes, broadcasts, loads/stores, mask loads/stores, streaming stores, reciprocal estimates, unpacking, test/movemask operations, constructors, casts, zero-extension, dual 128-bit load/store helpers, and scalar extraction.
- Many implementation functions carry `#[cfg_attr(test, assert_instr(...))]`, so the test suite checks both behavior and expected AVX instruction lowering where the harness supports it.
- Const-capable intrinsics are often tested from `const fn` tests using `crate::core_arch::assert_eq_const`, providing compile-time evaluation coverage in addition to runtime AVX execution.
- Some tests use `black_box` and pointer operations to exercise memory intrinsics without allowing trivial optimization away.
- Building this file requires the Rust compiler to recognize the declared `llvm.x86.*` intrinsics and the target to support x86/x86_64 AVX code generation. Running the embedded tests requires AVX-capable hardware or an appropriate test environment with AVX enabled.
- No local build or test command was run for this research note; signals are based on the source file's own annotations and embedded test module.
