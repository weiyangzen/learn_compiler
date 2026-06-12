# Research: sources/rust/src/tools/miri/src/shims/x86/sse.rs

## Purpose

This file emulates selected SSE LLVM intrinsics for Miri, focused on 128-bit single-precision floating-point operations and scalar comparisons/conversions.

## Important APIs/data structures

- `EvalContextExt::emulate_x86_sse_intrinsic` dispatches `llvm.x86.sse.*` names after requiring the `sse` target feature.
- It reuses shared helpers from `x86/mod.rs`: `FloatBinOp`, `FloatUnaryOp`, `bin_op_simd_float_first`, `bin_op_simd_float_all`, `unary_op_ss`, and `unary_op_ps`.
- Supported intrinsic groups include scalar and packed min/max, reciprocal and reciprocal-square-root approximations, scalar and packed comparisons, ordered/unordered compare-to-integer forms, and scalar float-to-int conversions.

## Control flow

The dispatcher strips the SSE prefix and matches the intrinsic name. Scalar `ss` operations apply to lane zero and copy remaining lanes from the input vector. Packed `ps` operations apply to every lane.

Comparison intrinsics either use an immediate decoded by `FloatBinOp::cmp_from_imm` or hard-coded comparison names such as `comieq.ss` and `ucomilt.ss`. The `comi` and `ucomi` variants are treated the same because Miri does not expose SSE exception/status register behavior.

Conversion intrinsics read lane zero, select nearest or truncating rounding according to the intrinsic name, call `float_to_int_checked`, and fall back to the minimum destination integer on NaN or out-of-range input to match SSE semantics.

## Dependencies

The file depends on `rustc_apfloat::ieee::Single`, `rustc_abi::CanonAbi`, compiler type/symbol APIs, and shared x86 helper functions from `mod.rs`. It uses Miri SIMD projection, scalar float conversion, immediate reading, and destination writes.

## Integration points

`x86/mod.rs` delegates names beginning with `sse.` to this file. Shared helpers keep SSE behavior consistent with AVX forms where operations overlap, especially comparison masks and min/max semantics.

## Risks

The implementation does not model SSE status or exception flags. Signaling versus quiet comparison variants are intentionally treated equally. Approximate reciprocal operations rely on shared random-error modeling rather than exact hardware results.

Only selected SSE intrinsics are implemented. Unsupported names return `NotSupported` to the upper intrinsic emulation layer.

## Test/build signals

There are no local tests. Runtime guards include the `sse` target-feature check, signature validation, SIMD length assertions inside helpers, and checked float-to-int conversion fallback behavior.
