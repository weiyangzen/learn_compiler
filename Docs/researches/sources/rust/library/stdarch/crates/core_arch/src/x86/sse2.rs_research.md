# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/sse2.rs

## Purpose

This file implements Rust's x86 SSE2 intrinsic surface for `core_arch`. It exposes stable wrappers matching Intel intrinsic names for integer `__m128i` operations, double-precision `__m128d` operations, memory fences/cache operations, aligned and unaligned loads/stores, non-temporal stores, casts, shuffles, conversions, comparisons, and constructors. Most entry points are `#[target_feature(enable = "sse2")]`, with `_mm_pause` intentionally available without a target feature because `pause` is documented here as a safe no-op-compatible instruction on older CPUs.

The implementation is both a user-facing API layer and a compiler-codegen contract. Public functions are annotated with stability attributes, const-unstable support where available, immediate-argument compatibility attributes, and test-only `assert_instr` expectations that pin important machine-instruction lowering.

## Important APIs/Data Structures

The main public data types are imported from `crate::core_arch::x86::*`: `__m128i` for 128-bit integer vectors, `__m128d` for two-lane `f64` vectors, and `__m128` where SSE2 conversions or casts interact with single-precision vectors. The file repeatedly converts those wrappers to lane vectors such as `i8x16`, `u8x16`, `i16x8`, `u16x8`, `i32x4`, `u32x4`, `i64x2`, `u64x2`, and `f32x4` through helper accessors like `as_i16x8()` and through `transmute`.

Integer APIs include wrapping arithmetic (`_mm_add_epi*`, `_mm_sub_epi*`), saturating arithmetic (`_mm_adds_*`, `_mm_subs_*`), averages, min/max, multiply variants, sum-of-absolute-differences, packed comparisons, logical operations, shifts, packing, extraction/insertion, movemask, shuffles, unpacking, constructors, and integer loads/stores. Double APIs include scalar and packed arithmetic, min/max/sqrt, bitwise operations on double vectors, ordered/unordered comparisons, COMI/UCOMI scalar predicates, float/integer conversions, constructors, movemask, double loads/stores, casts, undefined-value helpers, and unpack/shuffle helpers.

Important helper mechanisms are `simd_add`, `simd_sub`, `simd_mul`, `simd_div`, `simd_shl`, `simd_shr`, `simd_saturating_add`, `simd_saturating_sub`, `simd_cast`, `simd_shuffle!`, `simd_extract!`, `simd_insert!`, `simd_bitmask`, `simd_imax`, and `simd_imin`. Compile-time immediate APIs use const generics plus `static_assert_uimm_bits!` and `#[rustc_legacy_const_generics]` to preserve C intrinsic-style argument ordering.

The private `unsafe extern "C"` block declares LLVM x86 SSE2 intrinsics such as `pause`, `clflush`, `lfence`, `mfence`, `pmaddwd`, `psadbw`, variable shift intrinsics, conversion intrinsics, mask-move, min/max, comparison, COMI/UCOMI, and truncating conversion hooks. Non-temporal stores use `crate::arch::asm!` with `vps!` for `movntdq`, `movnti`, and `movntpd`.

## Control Flow

Most functions are direct wrappers: validate any immediate argument, convert the wrapper type to the lane representation needed by generic SIMD or LLVM, perform one vector operation, then cast back. Const-friendly wrappers prefer generic SIMD operations so they can be evaluated in const contexts under `stdarch_const_x86`.

Several groups have small but important internal control flow. Byte shifts `_mm_slli_si128` and `_mm_srli_si128` delegate to private const implementations that compute shuffle masks from `IMM8`; shifts at or beyond the vector width become zero lanes where Intel semantics require it. Arithmetic right shifts clamp oversized immediates to the sign-fill limit. Packing functions clamp widened lanes before shuffling/casting down to narrower lanes. Scalar double operations preserve the non-low lane from the first operand by inserting only the low-lane result.

Some wrappers bypass generic SIMD to preserve exact instruction or semantic behavior. `_mm_madd_epi16` calls `pmaddwd` explicitly because a generic implementation would be optimized into a different pattern and lose the required instruction. Floating min/max, ordered/unordered comparisons, COMI/UCOMI predicates, and rounding/truncating conversions go through LLVM x86 intrinsics where IEEE/Intel edge behavior and instruction selection matter. Streaming stores use inline assembly because comments note LLVM LangRef ambiguity for the desired non-temporal memory operation.

## Dependencies

The file depends on `crate::core_arch::{simd::*, x86::*}` for vector types and x86-specific wrappers, `crate::intrinsics::simd::*` for portable SIMD primitives, `crate::intrinsics::sqrtf64` for scalar double square root, and `crate::{mem, ptr}` for zero initialization and raw memory access. It uses compiler attributes such as `#[target_feature]`, `#[stable]`, `#[rustc_const_unstable]`, `#[rustc_legacy_const_generics]`, and test-only `stdarch_test::assert_instr`.

The lower layer is LLVM's `llvm.x86.sse2.*` intrinsic namespace for instructions that cannot be represented reliably with generic SIMD. Memory operations depend on Rust pointer semantics: aligned loads/stores dereference typed pointers, unaligned full-vector operations use `copy_nonoverlapping` or `write_unaligned`, and narrow unaligned operations use `read_unaligned`/`write_unaligned`.

## Integration Points

This file is re-exported through the x86 architecture module and forms part of Rust's stable `core::arch::x86`/`std::arch::x86` SSE2 API. Later extension files can build on these helpers; for example SSE3's `_mm_loaddup_pd` delegates to `_mm_load1_pd`, which is defined here. The public constructors, casts, loads, comparison helpers, and assertion helpers are also used by the inline tests in this file and by sibling architecture intrinsic modules.

Compiler integration is explicit: `assert_instr` tests bind wrappers to expected mnemonics, `#[target_feature(enable = "sse2")]` controls call legality and code generation, and const attributes integrate with ongoing const-evaluation support for architecture intrinsics. The extern LLVM declarations and inline assembly are hard integration points with rustc/LLVM backend behavior.

## Risks

The largest risks are semantic mismatches with Intel intrinsics and backend lowering changes. Immediate shifts, shuffles, extraction, insertion, scalar-lane preservation, signed versus unsigned saturation, and comparison predicates are all easy to implement with the wrong lane order or overflow behavior. Floating-point min/max and ordered/unordered comparisons are especially sensitive to NaN and signed-zero behavior, which explains the use of LLVM x86 intrinsics in several cases.

Unsafe memory APIs carry alignment and aliasing obligations. `_mm_load_si128`, `_mm_store_si128`, `_mm_load_pd`, and `_mm_store_pd` require 16-byte alignment; unaligned variants intentionally use unaligned pointer operations. Non-temporal stores and `_mm_maskmoveu_si128` require callers to issue `_mm_sfence` before later access to the mutated memory, and the inline-assembly forms must remain correct across AT&T/Intel syntax handling through `vps!`.

There is also codegen fragility. Comments call out cases where LLVM emits different instructions than expected, where `movups` currently appears for stores that conceptually map to `movdqu`/`movupd`, and where MSVC/x86 targets differ. Refactoring generic-SIMD implementations can accidentally break const evaluation, instruction assertions, or AVX-512 tests that depend on exact shuffle forms.

## Test/Build Signals

The inline `#[cfg(test)] mod tests` is extensive. It uses `stdarch_test::simd_test`, `assert_eq_const`, lane equality helpers, and `black_box` to validate arithmetic, saturation boundaries, shifts, logical operations, comparisons, conversions, constructors, loads/stores, streams, casts, shuffles, and unpacking under `enable = "sse2"`. Many tests are `const fn`, providing coverage for the const-enabled intrinsic implementations as well as runtime behavior.

Build signals come from attributes and codegen tests: every `#[target_feature(enable = "sse2")]` wrapper must compile only in the proper target-feature context, and `#[cfg_attr(test, assert_instr(...))]` checks that representative wrappers lower to expected SSE2 instructions. Target-specific `cfg_attr` exclusions for MSVC/x86 show known backend differences that should be preserved when changing tests or implementations.
