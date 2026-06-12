# Research: sources/rust/src/tools/miri/src/shims/x86/avx.rs

## Purpose

This file emulates selected AVX LLVM intrinsics for Miri, mainly 256-bit floating-point operations, variable permutes, unaligned vector load, vector tests, and AVX zeroing hints.

## Important APIs/data structures

- `EvalContextExt::emulate_x86_avx_intrinsic` dispatches `llvm.x86.avx.*` names after requiring the `avx` target feature.
- It reuses shared helpers from `x86/mod.rs`: `FloatBinOp`, `FloatUnaryOp`, `bin_op_simd_float_all`, `round_all`, `conditional_dot_product`, `convert_float_to_int`, `unary_op_ps`, `test_bits_masked`, and `test_high_bits_masked`.
- Supported operation groups include packed min/max for `ps` and `pd`, rounding, reciprocal/reciprocal-square-root approximations, dot product, comparisons, float-to-int conversions, `vpermilvar`, `ldu.dq.256`, `ptestnzc.256`, `vtest*`, `vzeroupper`, and `vzeroall`.

## Control flow

The dispatcher strips the AVX prefix and matches each intrinsic group. Float arithmetic and comparisons validate signatures, choose a shared semantic enum or rounding mode, then call common SIMD helpers.

Variable permutes project operands to SIMD lanes and copy selected elements. `vpermilvar.ps` shuffles within four-lane 128-bit chunks using low two control bits; `vpermilvar.pd` shuffles within two-lane chunks using bit one of the control lane.

`ldu.dq.256` reads a pointer and performs an unaligned non-overlapping memory copy into the destination. Test intrinsics compute boolean masks and write scalar `i32` results. `vzeroupper` and `vzeroall` are modeled as no-ops after signature validation because they are performance hints from Miri's point of view.

## Dependencies

The file depends on `rustc_apfloat` single/double types, `rustc_abi::CanonAbi`, Miri SIMD projection/copy/memory helpers, and shared x86 helper functions in `mod.rs`.

## Integration points

`x86/mod.rs` delegates names beginning with `avx.` to this file. This file in turn shares most floating-point and mask-test behavior with SSE/SSE2/SSE4 helpers through common functions in `x86/mod.rs`, ensuring AVX semantics stay aligned with other vector widths.

## Risks

Only selected AVX intrinsics are implemented. Floating conversions assume the default/current SSE rounding mode as documented in comments because Miri does not model the SSE status/control register. Reciprocal and reciprocal-square-root helpers use approximate error injection from shared math helpers rather than exact hardware results.

Permute code relies on lane-count assertions and chunking assumptions. Memory copy for unaligned load assumes the intrinsic lowering provides a valid pointer and destination layout.

## Test/build signals

There are no local tests. The strongest signals are target-feature checks, `check_shim_sig_lenient`, SIMD length assertions, and shared helper coverage in `x86/mod.rs`. Unsupported names return `EmulateItemResult::NotSupported`.
