# Research: sources/rust/library/stdarch/crates/core_arch/src/x86/vpclmulqdq.rs

## Purpose
This file implements vector carry-less multiplication intrinsics for VPCLMULQDQ on 256-bit and 512-bit vectors.

## Important APIs/Data Structures
- `_mm512_clmulepi64_epi128<const IMM8>` performs carry-less 64x64 polynomial multiplication in each of four 128-bit lanes of `__m512i`.
- `_mm256_clmulepi64_epi128<const IMM8>` performs the same operation in each of two 128-bit lanes of `__m256i`.
- `IMM8` selects which 64-bit half of each 128-bit lane is used from each input; only bits 0 and 4 are semantically meaningful, though the API validates an 8-bit immediate.

## Control Flow
Both wrappers validate `IMM8` and call width-specific LLVM `pclmulqdq` intrinsics. The 512-bit form is gated with `vpclmulqdq,avx512f`; the 256-bit form is gated with `vpclmulqdq`. Tests compare vectorized lane results against scalar `_mm_clmulepi64_si128` for several immediate selections.

## Dependencies
- Imports `__m256i` and `__m512i` from `crate::core_arch::x86`.
- Uses LLVM externs `llvm.x86.pclmulqdq.256` and `.512`.
- Test code depends on x86 lane extraction, broadcast/set helpers, and `stdarch_test::simd_test`.

## Integration Points
This module exposes VPCLMULQDQ APIs in the x86 namespace and aligns them with existing PCLMULQDQ scalar intrinsic semantics. It is useful for cryptographic and checksum implementations that can process multiple 128-bit polynomial lanes in parallel.

## Risks
- The implementation notes that x86 and x86_64 codegen names differ, so opcode assertions are architecture-sensitive.
- Immediate selection is easy to misuse because only two bits select source halves.
- 512-bit gating includes AVX512F because LLVM otherwise has lowering issues, even if Intel documentation does not require it in the same way.

## Test/Build Signals
Known-answer tests use constants from Intel carry-less multiplication material and verify all common immediate selections. Additional tests decompose wide vectors and compare to scalar lane results. `assert_instr(vpclmul, IMM8 = 0)` verifies expected lowering.
