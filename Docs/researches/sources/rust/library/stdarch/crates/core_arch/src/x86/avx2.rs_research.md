# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/avx2.rs

## Purpose

This file implements the Rust `core_arch` x86 AVX2 intrinsic surface. It exposes Intel/AMD-style AVX2 functions such as `_mm256_add_epi32`, `_mm256_shuffle_epi8`, `_mm256_i32gather_ps`, `_mm256_permutevar8x32_epi32`, and `_mm256_extract_epi16` as stable Rust APIs with `#[target_feature(enable = "avx2")]`.

The implementations mostly translate each vendor intrinsic into Rust SIMD operations (`simd_add`, `simd_shuffle!`, `simd_select`, casts, bit operations) or into LLVM x86 AVX2 intrinsics when generic SIMD would not reliably produce the required machine instruction. The file also contains a large in-file `#[cfg(test)]` test module that validates functional behavior and, through `assert_instr`, validates expected instruction selection for many wrappers.

## Important APIs and Data Structures

The public API is a broad set of AVX2 intrinsics over x86 vector types imported from `crate::core_arch::x86::*`: `__m128`, `__m128d`, `__m128i`, `__m256`, `__m256d`, and `__m256i`. The file repeatedly views those opaque public vector types as internal lane vectors such as `i8x32`, `u8x32`, `i16x16`, `u16x16`, `i32x8`, `u32x8`, `i64x4`, and `u64x4` through methods like `as_i32x8()` and `as_m256i()`.

Key API families:

- Arithmetic and comparisons: absolute value, add/subtract, saturating add/subtract, min/max, averages, equality, greater-than, multiply variants, horizontal add/subtract, and SAD-style operations.
- Bitwise operations: `_mm256_and_si256`, `_mm256_andnot_si256`, `_mm256_or_si256`, `_mm256_xor_si256`, and `_mm256_movemask_epi8`.
- Shuffle, blend, unpack, insert, extract, and broadcast operations: immediate-controlled functions use const generics and `#[rustc_legacy_const_generics]`; runtime-controlled functions call LLVM intrinsics when needed.
- Conversions and packing: sign-extension, zero-extension, saturated pack down from wider lanes, and extraction of byte/word elements.
- Memory operations: gather APIs for `i32`, `i64`, `f32`, and `f64` with i32 or i64 offsets; maskload/maskstore; non-temporal `_mm256_stream_load_si256`.
- Shift operations: immediate shifts, whole-lane byte shifts, scalar-count shifts, and per-lane variable shifts for 32-bit and 64-bit elements.

Compile-time immediates are guarded with macros such as `static_assert_uimm_bits!` and `static_assert_imm8_scale!`. Many functions are `pub const fn` under `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`, which means the file is also part of the const-evaluation compatibility surface for architecture intrinsics.

The private `unsafe extern "C"` block declares LLVM intrinsics by `#[link_name]`, including AVX2 helpers for multiply-add, byte shuffle, permutes, gathers, sign operations, variable-count shifts, SAD, and `mpsadbw`. These declarations are implementation details but are critical for preserving exact instruction lowering.

## Control Flow

Most functions are straight-line wrappers:

1. Reinterpret the public vector type into a lane vector.
2. Apply a generic SIMD operation, a `simd_shuffle!`, or an LLVM intrinsic.
3. Reinterpret the result back into the public return type.

Immediate-controlled functions add compile-time validation and then build shuffle masks or apply edge-case rules matching hardware semantics. Examples include `_mm256_alignr_epi8`, which special-cases shifts of 16, more than 16, and at least 32 bytes before producing a per-lane shuffle; `_mm256_bslli_epi128` and `_mm256_bsrli_epi128`, which synthesize byte-lane shifts with zero input plus computed masks; and immediate shifts, which zero the result when the shift count exceeds lane width.

Gather functions share a repeated flow: validate the scale const generic, convert typed pointers to `*const i8`, convert offsets and masks to the expected lane vector shape, provide an all-zero or caller-provided source vector, then call the matching LLVM gather intrinsic. Masked gather variants preserve source values where mask lanes are not active.

Memory maskload and maskstore functions derive lane masks from the sign bit of each mask element by shifting right by 31 or 63, then call `simd_masked_load!` or `simd_masked_store!` with unaligned access. `_mm256_stream_load_si256` is the main outlier: it uses inline assembly to emit `vmovntdqa` and requires the caller to satisfy the documented 32-byte alignment constraint.

The test module is a long sequence of `#[simd_test(enable = "avx2")]` tests. Tests construct vectors with `_mm*_set*` helpers, call the intrinsic under test, and compare with expected vectors via `assert_eq_m128*`, `assert_eq_m256*`, or scalar array equality. Several tests are `const fn`, mirroring the const-intrinsic work in the implementation.

## Dependencies

Internal dependencies:

- `crate::core_arch::{simd::*, x86::*}` supplies vector aliases, architecture types, constructors, casts, comparison helpers, mask helpers, and existing x86/AVX functions reused by this file.
- `crate::intrinsics::simd::*` supplies generic SIMD primitives such as arithmetic, comparisons, casts, shuffles, selects, min/max, bit masks, and masked load/store macros.
- Existing x86 helpers from the same module family are used directly, including zero/set constructors, casts, `_mm256_permute2f128_si256`, `_mm256_undefined_pd`, and scalar/vector insertion helpers in tests.
- `crate::arch::asm!` is used by `_mm256_stream_load_si256`.

External or toolchain dependencies:

- LLVM x86 AVX2 intrinsics are referenced by exact `link_name` strings, such as `llvm.x86.avx2.gather.d.d.256`, `llvm.x86.avx2.pshuf.b`, and `llvm.x86.avx2.permps`.
- `stdarch_test::assert_instr` checks expected instruction emission in test builds.
- `stdarch_test::simd_test` runs tests only when AVX2 is available/enabled.

## Integration Points

This file is included by the x86 architecture module as `mod avx2;` and re-exported with `pub use self::avx2::*`, so its public functions become part of the `core::arch::x86` and, through sibling architecture plumbing, the `std::arch` x86 intrinsic surface.

The file integrates with Rust stability and feature-gating metadata. Most APIs are marked `#[stable(feature = "simd_x86", since = "1.27.0")]`; newer aliases or updates such as `_mm_broadcastsi128_si256` and `_mm256_stream_load_si256` use `simd_x86_updates` with later stabilization. Const-capable wrappers also carry the unstable `stdarch_const_x86` marker.

Instruction-level integration is explicit. `#[target_feature(enable = "avx2")]` tells the compiler these functions require AVX2 codegen. `#[cfg_attr(test, assert_instr(...))]` connects individual wrappers to the expected assembly mnemonic, and direct LLVM intrinsic declarations ensure operations such as gather, byte shuffle, sign, and multiply-add lower through the intended backend paths.

## Risks

The main correctness risk is matching Intel lane semantics exactly. AVX2 often operates independently on 128-bit lanes even when using a 256-bit register. Functions such as `_mm256_alignr_epi8`, `_mm256_shuffle_epi8`, lane byte shifts, and unpack operations rely on carefully constructed masks; a small index error can preserve type correctness while returning subtly wrong data.

Const generic immediates are another sensitive area. Hardware semantics differ for out-of-range shift counts, lane byte shifts, and immediate selectors. The `static_assert_*` checks and explicit branches are essential; changing them can create compile-time acceptance of invalid immediates or wrong zeroing behavior.

Several public functions are `unsafe` because they read from raw pointers or require alignment. Gather and maskload functions depend on valid addresses for all active lanes. `_mm256_stream_load_si256` specifically documents 32-byte alignment and uses inline assembly, making it more dependent on backend register constraints and memory safety preconditions.

Some implementations deliberately call LLVM intrinsics instead of generic SIMD to preserve instruction selection. `_mm256_madd_epi16` documents an optimizer concern where a generic implementation could erase the `vpmaddwd` pattern used by algorithms such as Adler-32 or base64. Rewriting such functions to cleaner-looking generic SIMD may regress generated code.

Because many wrappers are stable public APIs, behavior is compatibility-sensitive. Any change can affect downstream crates relying on exact intrinsic behavior, const-evaluation availability, or generated instruction forms.

## Test and Build Signals

The file has dense in-file tests under `#[cfg(test)] mod tests`. They cover arithmetic, saturation boundaries, comparisons, conversion, broadcasts, blends, shuffles, lane operations, maskload/maskstore, gathers, shifts, permutes, packing, extract operations, and special cases such as `_mm256_alignr_epi8` with immediate values 0, 4, 15, 16, 17, and 33.

Build/test signals are both functional and codegen-oriented:

- `#[simd_test(enable = "avx2")]` confirms tests run with the target feature enabled.
- `assert_eq_m128*` and `assert_eq_m256*` validate vector results.
- `#[cfg_attr(test, assert_instr(...))]` validates instruction selection for many functions, including cases where LLVM emits equivalent floating-point mnemonics for integer bit operations or broadcasts.
- Const tests exercise wrappers that have been made `const fn`, providing a signal for the unstable `stdarch_const_x86` path.

I did not run the Rust test suite as part of this research pass. The report is based on direct inspection of the listed source file.
