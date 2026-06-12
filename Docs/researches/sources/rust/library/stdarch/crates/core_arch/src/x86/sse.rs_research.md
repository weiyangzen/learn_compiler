# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/sse.rs

## Purpose

This file implements Rust's `core_arch` bindings for x86 Streaming SIMD Extensions (SSE) single-precision floating-point intrinsics. It exposes stable public functions and constants that mirror Intel intrinsic names, attach `#[target_feature(enable = "sse")]`, and map each operation either to portable Rust SIMD building blocks, explicit LLVM x86 intrinsics, memory operations, or inline assembly.

The module is intentionally close to the hardware contract. Most APIs preserve Intel semantics around low-lane scalar operations, packed four-lane `f32` operations, ordered/unordered comparisons, MXCSR state, prefetch hints, non-temporal stores, and exact instruction selection checked under tests.

## Important APIs/Data Structures

- Core vector type: `__m128`, representing four packed `f32` lanes. The implementation also reinterprets values through `__m128i`, `f32x4`, `i32x4`, and `u32x4` for bitwise operations, masks, and tests.
- Arithmetic intrinsics: `_mm_add_ss`, `_mm_add_ps`, `_mm_sub_ss`, `_mm_sub_ps`, `_mm_mul_ss`, `_mm_mul_ps`, `_mm_div_ss`, `_mm_div_ps`, `_mm_sqrt_ss`, `_mm_sqrt_ps`, `_mm_rcp_ss`, `_mm_rcp_ps`, `_mm_rsqrt_ss`, `_mm_rsqrt_ps`.
- Min/max and bitwise APIs: `_mm_min_ss`, `_mm_min_ps`, `_mm_max_ss`, `_mm_max_ps`, `_mm_and_ps`, `_mm_andnot_ps`, `_mm_or_ps`, `_mm_xor_ps`.
- Comparison APIs: scalar mask-returning comparisons `_mm_cmpeq_ss` through `_mm_cmpunord_ss`, packed comparisons `_mm_cmpeq_ps` through `_mm_cmpunord_ps`, and integer scalar comparison predicates `_mm_comi*_ss` and `_mm_ucomi*_ss`.
- Conversion and construction APIs: `_mm_cvtss_si32`, `_mm_cvttss_si32`, aliases such as `_mm_cvt_ss2si`, `_mm_cvtss_f32`, `_mm_cvtsi32_ss`, `_mm_set_ss`, `_mm_set1_ps`, `_mm_set_ps`, `_mm_setr_ps`, `_mm_setzero_ps`, and `_mm_undefined_ps`.
- Shuffle and lane movement APIs: `_MM_SHUFFLE`, `_mm_shuffle_ps`, `_mm_unpackhi_ps`, `_mm_unpacklo_ps`, `_mm_movehl_ps`, `_mm_movelh_ps`, `_mm_move_ss`, `_mm_movemask_ps`, and `_MM_TRANSPOSE4_PS`.
- Load/store APIs: `_mm_load_ss`, `_mm_load1_ps`, `_mm_load_ps`, `_mm_loadu_ps`, `_mm_loadr_ps`, `_mm_store_ss`, `_mm_store1_ps`, `_mm_store_ps`, `_mm_storeu_ps`, `_mm_storer_ps`, and aliases.
- Ordering/control APIs: `_mm_sfence`, `_mm_getcsr`, `_mm_setcsr`, `_MM_GET_*`, `_MM_SET_*`, MXCSR flag constants, prefetch hint constants, `_mm_prefetch`, and `_mm_stream_ps`.
- External LLVM intrinsic declarations are collected in one `unsafe extern "C"` block for reciprocal, reciprocal square root, min/max, comparisons, integer conversions, fences, MXCSR load/store, prefetch, and scalar compare.

## Control Flow

Most public functions are thin single-expression wrappers. Packed arithmetic delegates to generic SIMD intrinsics such as `simd_add`, `simd_sub`, `simd_mul`, `simd_div`, and `simd_fsqrt`. Scalar arithmetic extracts lane 0 with `_mm_cvtss_f32`, computes on that lane, and reinserts the result with `simd_insert!`, preserving the upper lanes from the first operand.

Comparison wrappers encode Intel comparison predicates as immediate values. Less-than/equal forms pass operands directly to `cmpss` or `cmpps`; greater-than forms usually reverse operands and use the corresponding less-than predicate. Scalar greater-than variants then shuffle the computed low-lane result back into a vector that preserves the upper lanes of `a`.

Construction and shuffle APIs mostly build `__m128` directly or use `simd_shuffle!` with explicit lane indices. `_mm_shuffle_ps` validates its const mask with `static_assert_uimm_bits!(MASK, 8)` and decodes two-bit fields into lane selectors from `a` and `b`. `_MM_TRANSPOSE4_PS` composes unpack and move operations in the standard four-row transpose sequence.

Memory APIs split along alignment contracts. Aligned loads/stores cast the pointer to `*const __m128` or `*mut __m128`; unaligned load/store use byte-wise `ptr::copy_nonoverlapping` to avoid imposing Rust `f32` alignment. Reverse load/store variants combine aligned access with a lane-reversal shuffle. `_mm_stream_ps` uses inline assembly for `movntps` rather than an LLVM intrinsic.

MXCSR helpers read-modify-write the MXCSR register through deprecated `_mm_getcsr` and `_mm_setcsr`. The `_MM_GET_*` helpers mask selected bits, and `_MM_SET_*` helpers replace only the relevant bit field. `_mm_prefetch` maps const hint bits to LLVM `prefetch` parameters for read/write intent and locality.

## Dependencies

- Imports from `crate::core_arch::{simd::*, x86::*}` provide architecture vector types, SIMD aliases, and helper assertions/macros.
- Imports from `crate::intrinsics::simd::*` provide generic SIMD operations such as arithmetic, bitwise ops, comparisons, bitmasks, and shuffles.
- `crate::intrinsics::sqrtf32` is used for scalar square root.
- `mem` and `ptr` support transmutation, zero initialization, size calculation, address extraction, and raw byte copies for unaligned memory.
- Test-only dependencies include `stdarch_test::assert_instr`, `stdarch_test::simd_test`, `crate::core_arch::assert_eq_const`, `crate::hint::black_box`, and SIMD test helpers.
- LLVM dependency is explicit through `#[link_name = "llvm.x86.sse..."]` declarations and `#[link_name = "llvm.prefetch"]`.
- Inline assembly dependency appears in `_mm_stream_ps`, using `crate::arch::asm!` and the `vps!` helper to emit the proper non-temporal store mnemonic form.

## Integration Points

- The public functions are part of the x86 `stdarch`/`core_arch` intrinsic surface and are intended to be re-exported through Rust's architecture modules for users who enable or dynamically check SSE support.
- Every function that maps to a real SSE instruction is annotated with `#[target_feature(enable = "sse")]`, binding the API to Rust's CPU-feature safety model and codegen.
- `#[stable(feature = "simd_x86", since = "1.27.0")]` marks most APIs as stable Rust intrinsic surface; many pure wrappers also carry `#[rustc_const_unstable(feature = "stdarch_const_x86", issue = "149298")]` for const-evaluation work.
- `#[cfg_attr(test, assert_instr(...))]` integrates with stdarch instruction tests to ensure wrappers lower to expected x86 instructions, with target-specific exceptions for x86/MSVC/i586 behavior.
- Intel intrinsic guide links in doc comments define the external compatibility contract for names, argument order, lane order, alignment, masks, and exception behavior.
- The test module is colocated and exercises behavior under `#[simd_test(enable = "sse")]`, so the source file itself is both implementation and focused behavioral specification.

## Risks

- Scalar intrinsics must preserve upper lanes from the first operand. Implementations that use a packed operation and then mask incorrectly can silently change lanes 1..3.
- Min/max cannot be replaced by generic LLVM minimum/maximum-number intrinsics because signed-zero behavior differs. The tests explicitly document this for `_mm_min_ps` and `_mm_max_ps`.
- Ordered, unordered, and negated comparisons are sensitive to NaN behavior and immediate values. Several scalar negated comparison tests note gaps around signaling/quiet NaN distinctions.
- Aligned load/store APIs rely on callers satisfying 16-byte alignment; violating that can cause hardware faults and is also unsafe Rust behavior around raw pointer dereference/casts.
- Unaligned load/store intentionally copy bytes to avoid alignment assumptions. Rewriting them as typed dereferences would change safety and codegen assumptions.
- MXCSR setters are deprecated because changing rounding, mask, or denormal modes conflicts with Rust floating-point assumptions and may cause undefined behavior. Any use or modification must respect the documentation warnings.
- Non-temporal stores require `_mm_sfence` before later access to the mutated memory. The Rust memory-model explanation treats pending non-temporal stores as asynchronous effects, so omitting the fence can create data-race-like behavior even on the same thread.
- Instruction assertions have target-specific cfg exceptions. Changes that look equivalent at the Rust level can break expected instruction selection on particular x86 targets or environments.

## Test/Build Signals

- The file contains an extensive `#[cfg(test)] mod tests` with `#[simd_test(enable = "sse")]` tests for arithmetic, approximate reciprocal/rsqrt tolerances, min/max signed-zero semantics, bitwise masks, scalar and packed comparisons, conversions, constructors, shuffles, loads, stores, movemask, fence, transpose, and stream store.
- `assert_instr` attributes check code generation for expected instructions such as `addss`, `addps`, `subss`, `mulps`, `divps`, `sqrtps`, `rcpps`, `rsqrtps`, `minps`, `maxps`, `cmpps` forms, `comiss`, `ucomiss`, `cvtss2si`, `cvttss2si`, `cvtsi2ss`, `movss`, `movaps`, `movups`, `shufps`, `unpck*ps`, `movmskps`, `sfence`, `stmxcsr`, `ldmxcsr`, `prefetch*`, and `movntps`.
- Many tests are `const fn`, signaling that the corresponding intrinsic wrappers are intended to remain const-compatible under the `stdarch_const_x86` experiment.
- Behavioral tests use exact vector equality for deterministic operations and approximate assertions for hardware reciprocal estimates. Comparison tests assert bit patterns through `to_bits()` rather than floating equality.
- Build coverage must include SSE-enabled x86 targets. Some instruction assertions are conditionally disabled or adjusted for i586, x86 MSVC, and x86_64 differences, so cross-target CI is important for this file.
