# Research: sources/rust/src/tools/miri/src/shims/x86/avx2.rs

## Purpose

This file emulates selected AVX2 LLVM intrinsics for Miri. It focuses on 256-bit integer SIMD operations such as saturated horizontal arithmetic, gathers, multiply-adds, packing, shuffling, shifts, SAD, sign operations, and permutes.

## Important APIs/data structures

- `EvalContextExt::emulate_x86_avx2_intrinsic` dispatches `llvm.x86.avx2.*` names after requiring the `avx2` target feature.
- It reuses shared integer/SIMD helpers from `x86/mod.rs`: `horizontal_bin_op`, `mpsadbw`, `pmaddbw`, `pmaddwd`, `pmulhrsw`, `psadbw`, `pshufb`, `psign`, packing helpers, `permute`, and `shift_simd_by_scalar`.
- Supported gather names cover dword/qword index and element variants for integer and floating vectors.

## Control flow

After prefix stripping and target-feature validation, the dispatcher matches each AVX2 intrinsic group. Most operations validate a lenient C ABI signature and forward to a shared helper with the selected operation.

Gather handling is implemented inline. It projects source, offsets, mask, and destination as SIMD vectors, validates scale as one of 1, 2, 4, or 8, and then for each destination lane either copies from memory at `slice + offset * scale` when the mask lane's high bit is set or copies the corresponding source lane. Extra destination lanes beyond the offset vector are zero-filled.

Shift operations select logical-left, logical-right, or arithmetic-right semantics and delegate to `shift_simd_by_scalar`, which interprets the shift count from a scalarized 128-bit operand.

## Dependencies

The file depends on compiler MIR binary operation identifiers for add/sub selection, `rustc_abi::CanonAbi`, Miri memory copy and SIMD projection APIs, and shared x86 helper functions from `mod.rs`.

## Integration points

`x86/mod.rs` delegates names beginning with `avx2.` to this file. AVX2 shares many helper implementations with SSSE3/SSE4 and AVX512 paths, which keeps semantics for operations like `pshufb`, packing, SAD, and multiply-add consistent across vector widths.

## Risks

Gather behavior is sensitive because it performs interpreted memory reads from computed addresses. It assumes scale validation and mask high-bit logic match LLVM/x86 lowering. The implementation fills unmatched destination lanes with zero in cases where destination has more lanes than offsets.

Only a subset of AVX2 is implemented. Unsupported names return `NotSupported`. Several helpers rely on assertions for lane widths and layout relationships, so malformed calls can panic.

## Test/build signals

There are no local tests. Runtime guards include the AVX2 target-feature requirement, signature validation, scale validation, lane-count assertions, and shared helper assertions. Build success depends on the shared helper names and semantics exported from `x86/mod.rs`.
