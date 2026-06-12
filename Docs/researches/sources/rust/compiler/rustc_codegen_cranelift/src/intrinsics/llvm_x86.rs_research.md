# Research: sources/rust/compiler/rustc_codegen_cranelift/src/intrinsics/llvm_x86.rs

## Purpose

This file emulates a large set of x86 LLVM intrinsics for SSE, SSE2, SSSE3, SSE4, AVX, AVX2, AES, SHA, CRC, PCLMUL, and timing instructions. It combines Cranelift scalar/vector operations, explicit lane loops, control-flow blocks, helper functions, and generated inline assembly for instructions without direct Cranelift equivalents.

## Important APIs/Data Structures

- `codegen_x86_llvm_intrinsic_call(fx, intrinsic, args, ret, target, span)`: x86 intrinsic dispatcher.
- `llvm_add_sub`: implements add-with-carry and sub-with-borrow using checked integer binops.
- `PackSize` and `PackWidth`: encode saturated pack result size/signedness and SSE vs AVX width.
- `pack_instruction`: shared implementation for `_mm{,256}pack{us,s}_epi{16,32}`-style intrinsics.
- Inline assembly integration through `CInlineAsmOperand` and `codegen_inline_asm_inner`.
- Shared SIMD helpers from `intrinsics/mod.rs` handle lane-wise and pair-wise lowering.

## Control Flow

The dispatcher matches exact intrinsic names and grouped alternatives. Some intrinsics are no-ops because they are performance hints, such as pause and vzeroupper. Loads and gathers materialize memory access, with AVX2 gathers building per-lane enabled/disabled blocks based on mask sign bits. Arithmetic, min/max, comparisons, shuffles, permutations, absolute value, averages, SAD, multiply-add, and pack instructions are lowered with lane loops and Cranelift integer/float ops.

Many exact CPU instructions are emitted through inline assembly wrappers, including `xgetbv`, selected conversions, CRC32, string compare instructions, PCLMUL, AES, SHA, `rdtsc`, and float-to-half conversion. Immediate operands are extracted from constants and produce span fatal diagnostics when required immediates are not constant. Unsupported names warn and emit a nounwind panic path, then successful paths jump to the provided return block.

## Dependencies

The file depends on rustc inline assembly register metadata, local inline assembly lowering, common intrinsic helpers, Cranelift integer/float/vector instructions, local numeric helpers, constant evaluation helpers for immediate operands, and type/layout operations from the prelude.

## Integration Points

`intrinsics/llvm.rs` delegates all `llvm.x86*` names here. The module is also an important consumer of inline assembly lowering, using it as a backend escape hatch for exact architectural instructions. Results are written to `CPlace` destinations and control returns to MIR lowering through the shared target block convention.

## Risks

- Hardware intrinsic semantics are dense; lane order, saturation limits, signedness, mask interpretation, immediate handling, and NaN behavior must match LLVM/stdarch expectations.
- Several paths use inline assembly with fixed registers, so register wrapper correctness in `inline_asm.rs` is critical.
- Some operations note incomplete unaligned handling or use scalar loops instead of vector instructions.
- Unsupported comparison modes use `todo!()` for always-false and always-true SSE compare predicates.
- Gather lowering creates explicit Cranelift blocks per lane, increasing IR size and relying on correct block sealing and parameters.

## Test/Build Signals

Signals include x86 stdarch tests across SSE through AVX2, especially gather, shuffle, pack, compare, carry/borrow, AES/SHA/CRC/PCLMUL, `rdtsc`, and conversion intrinsics. Tests should cover required-immediate diagnostics and unsupported intrinsic fallback warnings. Cranelift verifier failures would likely point to lane type mismatches, block parameter issues, or incorrect inline asm wrapper signatures.
