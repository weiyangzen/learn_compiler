# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/sse3.rs

## Purpose

This file implements the x86 SSE3 intrinsic surface for `core_arch`. It is a compact layer over SSE3 floating-point horizontal arithmetic, alternating add/subtract operations, duplicate-lane helpers, and the unaligned integer load intrinsic `_mm_lddqu_si128`.

All public intrinsic wrappers are marked `#[target_feature(enable = "sse3")]`, stable under `simd_x86`, and most pure vector operations are const-unstable under `stdarch_const_x86`. The file also includes inline tests that validate both lane semantics and expected instruction selection.

## Important APIs/Data Structures

The exported APIs are `_mm_addsub_ps`, `_mm_addsub_pd`, `_mm_hadd_pd`, `_mm_hadd_ps`, `_mm_hsub_pd`, `_mm_hsub_ps`, `_mm_lddqu_si128`, `_mm_movedup_pd`, `_mm_loaddup_pd`, `_mm_movehdup_ps`, and `_mm_moveldup_ps`.

The primary vector data structures are `__m128` for four `f32` lanes, `__m128d` for two `f64` lanes, and `__m128i` for 128-bit integer data. The file uses `as_f32x4()` and `as_f64x2()` to expose lane vectors, then combines `simd_add`, `simd_sub`, and `simd_shuffle!` to model SSE3 lane behavior. `_mm_lddqu_si128` is the only API backed by a local extern declaration, mapping to `llvm.x86.sse3.ldu.dq`.

## Control Flow

Most functions follow a simple three-step pattern: convert wrapper values to lane vectors, calculate an add/subtract or shuffle result, and return the shuffled vector. `_mm_addsub_ps` computes both `a + b` and `a - b` and shuffles lanes so even lanes subtract and odd lanes add. `_mm_addsub_pd` does the same for two `f64` lanes.

Horizontal add/subtract functions build two temporary vectors: one with even source lanes and one with adjacent odd lanes, then add or subtract them. For packed doubles, the shuffle pattern selects `[a0, b0]` and `[a1, b1]`; for packed singles, it selects adjacent pairs from `a` followed by adjacent pairs from `b`.

Duplicate helpers are pure shuffles. `_mm_movedup_pd` duplicates the low double lane; `_mm_movehdup_ps` duplicates odd-indexed single lanes; `_mm_moveldup_ps` duplicates even-indexed single lanes. `_mm_loaddup_pd` is an unsafe const wrapper that delegates to the SSE2 `_mm_load1_pd` helper rather than adding a new load implementation. `_mm_lddqu_si128` casts the input pointer to `*const i8`, calls the LLVM intrinsic, and transmutes the returned `i8x16` to `__m128i`.

## Dependencies

The file imports `crate::core_arch::{simd::*, x86::*}` for vector types and architecture helpers, and `crate::intrinsics::simd::*` for generic SIMD arithmetic and transmutation support. Test builds import `stdarch_test::assert_instr`.

The only local backend dependency is the `unsafe extern "C"` declaration for `llvm.x86.sse3.ldu.dq`. Other operations rely on generic SIMD operations and rustc/LLVM recognizing the idioms well enough to emit `addsubps`, `addsubpd`, `haddpd`, `haddps`, `hsubpd`, `hsubps`, `movddup`, `movshdup`, and `movsldup`, as asserted by tests. `_mm_loaddup_pd` depends on `_mm_load1_pd` from the SSE2 implementation in the same x86 module.

## Integration Points

This module extends the x86 intrinsic namespace beyond SSE2 and is consumed through Rust's public `core::arch::x86`/`std::arch::x86` APIs. Its functions interoperate directly with types and constructors from sibling modules: the tests use `_mm_setr_ps`, `_mm_setr_pd`, `_mm_setr_epi8`, and equality helpers imported from `crate::core_arch::x86::*`.

The file's integration with compiler codegen is encoded in `#[target_feature(enable = "sse3")]`, `#[cfg_attr(test, assert_instr(...))]`, and the LLVM `lddqu` intrinsic binding. The const-qualified wrappers also integrate with the broader const-evaluable x86 intrinsic effort through `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]`.

## Risks

The main semantic risk is lane-order mismatch. Alternating add/subtract and horizontal add/subtract intrinsics have lane layouts that are easy to reverse if the shuffle indices are changed without checking Intel ordering. Duplicate helpers are similarly small but index-sensitive.

Backend/codegen risk is also significant. Most wrappers are expressed as generic SIMD operations but are tested against specific SSE3 mnemonics; optimizer changes could still alter instruction selection. `_mm_lddqu_si128` is unsafe and relies on the LLVM intrinsic plus pointer cast preserving the intended unaligned-load behavior. `_mm_loaddup_pd` inherits the safety requirements of loading from a raw `*const f64`.

## Test/Build Signals

The inline test module uses `#[simd_test(enable = "sse3")]` for every public function. Const tests cover the pure shuffle/arithmetic wrappers and `_mm_loaddup_pd`; the `_mm_lddqu_si128` test checks that loading a prepared `__m128i` returns identical bytes.

Instruction-level build signals are attached to each public wrapper with `assert_instr`, including `addsubps`, `addsubpd`, `haddpd`, `haddps`, `hsubpd`, `hsubps`, `lddqu`, `movddup`, `movshdup`, and `movsldup`. A successful test build therefore checks both behavioral lane results and the expected SSE3 codegen shape.
