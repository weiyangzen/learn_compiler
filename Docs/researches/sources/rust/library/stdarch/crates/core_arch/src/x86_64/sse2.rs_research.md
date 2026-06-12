# Research: sources/rust/library/stdarch/crates/core_arch/src/x86_64/sse2.rs

## Purpose

`sse2.rs` provides x86_64-specific SSE2 intrinsics for `f64` to `i64` conversion, 64-bit scalar/vector moves, non-temporal stores, and `i64` to `f64` insertion.

## Important APIs/Data Structures

Public APIs include `_mm_cvtsd_si64`, `_mm_cvtsd_si64x`, `_mm_cvttsd_si64`, `_mm_cvttsd_si64x`, `_mm_stream_si64`, `_mm_cvtsi64_si128`, `_mm_cvtsi64x_si128`, `_mm_cvtsi128_si64`, `_mm_cvtsi128_si64x`, `_mm_cvtsi64_sd`, and `_mm_cvtsi64x_sd`.

## Control Flow

Conversion wrappers call LLVM externs or aliases. Move and insertion helpers use `_mm_set_epi64x`, `simd_extract!`, and `simd_insert!`. `_mm_stream_si64` emits inline `movnti` assembly using the shared `vps!` macro and requires a later `_mm_sfence` before normal access.

## Dependencies

Dependencies are `crate::core_arch::x86::*`, LLVM SSE2 externs, inline assembly, `vps!`, SIMD extract/insert macros, and `stdarch_test`.

## Integration Points

The module is re-exported from `x86_64/mod.rs`; it bridges shared SSE2 vector types with 64-bit scalar operations that only exist on x86_64.

## Risks

Risks include MXCSR-dependent conversion behavior, NaN/out-of-range sentinel results, unsafe raw pointer use in non-temporal stores, and memory-model ambiguity for streaming stores.

## Test/Build Signals

Tests cover conversion aliases, NaN and infinity behavior, vector/scalar move round trips, `_mm_cvtsi64_sd`, and `_mm_stream_si64` with a required `_mm_sfence`; the streaming test is ignored under Miri.
