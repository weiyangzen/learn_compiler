# Research: sources/rust/src/tools/miri/src/shims/x86/sse41.rs

## Purpose
Emulates selected SSE4.1 LLVM intrinsics in Miri, including vector insertion, unsigned packing, dot products, rounding, minimum-position search, multiple packed SAD, and bit-test predicates.

## Important APIs/Data Structures
`EvalContextExt::emulate_x86_sse41_intrinsic`, `conditional_dot_product`, `mpsadbw`, `packusdw`, `round_all`, `round_first`, `test_bits_masked`, plus Miri SIMD projection and scalar read/write APIs.

## Control Flow
The dispatcher gates on `sse4.1`, strips `llvm.x86.sse41.`, and switches by intrinsic. Simple operations delegate to shared helpers; `insertps` and `phminposuw` are implemented inline by projecting lanes, decoding immediates, copying or zeroing lanes, and writing the result.

## Dependencies
Depends on compiler ABI/layout metadata, `rustc_apfloat` single/double formats for rounding, Miri operand/place operations, and shared x86 shim helpers for packed arithmetic.

## Integration Points
Integrated into Miri intrinsic handling for `core::arch` SSE4.1 APIs such as `_mm_insert_ps`, `_mm_packus_epi32`, `_mm_dp_ps`, `_mm_round_*`, `_mm_minpos_epu16`, `_mm_mpsadbw_epu8`, and `_mm_testnzc_si128`.

## Risks
Immediate-byte decoding is the most fragile part: wrong bit selection changes lane movement, dot-product masks, or rounding modes. Another risk is preserving lane type and length assumptions for both 128-bit integer and floating vectors.

## Test/Build Signals
Build coverage comes from compiling Miri with these arms. Test signals should include target-feature gated SSE4.1 intrinsic cases for immediate masks, saturation, rounding modes, and ptest conditions.
