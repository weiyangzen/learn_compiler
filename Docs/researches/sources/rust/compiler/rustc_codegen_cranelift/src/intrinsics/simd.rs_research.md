# Research: sources/rust/compiler/rustc_codegen_cranelift/src/intrinsics/simd.rs

## Purpose
This file lowers Rust SIMD intrinsics to Cranelift IR. It is the backend-specific dispatcher for lane-wise casts, comparisons, shuffles, insertion/extraction, reductions, mask operations, pointer arithmetic, gathers/scatters, and masked loads/stores.

## Important APIs/Data Structures
The primary API is `codegen_simd_intrinsic_call`, which receives a `FunctionCx`, intrinsic symbol, generic args, MIR operands, return `CPlace`, target block, and span. It operates through `CValue` and `CPlace` lane helpers, `Ty::simd_size_and_type`, `cranelift_codegen` builders, `MemFlags`, `Offset32`, and `SimdAlign`. `report_simd_type_validation_error` emits frontend diagnostics and inserts a trap to keep Cranelift verification valid after an invalid monomorphization.

## Control Flow
The function is a large symbol match over `sym::simd_*`. Most arms validate SIMD inputs, compute lane counts and lane types, then iterate lanes and write each result into the return place. Shuffle intrinsics decode const indexes, reductions fold lanes, mask operations branch per lane, and unsupported symbols fall through to an error plus trap before the normal jump to the MIR target block.

## Dependencies
It depends on the intrinsics module prelude, `crate::prelude`, `codegen_f16_f128` for f16/f128 comparisons and math gaps, `crate::num` for saturating and float min/max behavior, and `crate::constant` for MIR constant evaluation. Endianness from `rustc_abi` controls bitmask ordering.

## Integration Points
The file integrates with MIR intrinsic lowering and uses `value_and_place` lane APIs for memory-backed vector access. It calls into Cranelift directly for scalar operations, into libc-style math functions for some float operations, and into panic/diagnostic paths through `TyCtxt::dcx`.

## Risks
Many operations are intentionally scalarized rather than using vector instructions, so performance can lag native vector lowering. Dynamic lane indexes rely on generated pointer arithmetic and assume previous validation. Several f16/f128 paths are temporary workarounds. Mask endianness and array-vs-integer mask representations are correctness-sensitive. Some validation is `assert!`/`span_fatal`, so malformed intrinsic use can become hard failures.

## Test/Build Signals
SIMD correctness is exercised by codegen tests that instantiate Rust SIMD intrinsics, especially shuffle, mask, gather/scatter, reductions, and f16/f128 paths. Build failures will commonly appear as Cranelift verifier errors, invalid monomorphization diagnostics, or mismatches in stdarch-style tests.
