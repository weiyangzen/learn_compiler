# Research: sources/rustc_codegen_gcc/src/intrinsic/simd.rs

## Purpose

This file lowers rustc generic SIMD intrinsics into libgccjit IR for the GCC codegen backend. It is the backend's central compatibility layer for vector comparisons, arithmetic, lane movement, masks, pointer/provenance casts, reductions, floating math intrinsics, and feature-gated masked memory operations.

## Important APIs and Data Structures

The primary API is `generic_simd_intrinsic`, which receives a `Builder`, intrinsic `Symbol`, MIR operands, Rust return type, GCC return type, and source span. Important local helpers include validation macros, `simd_bswap`, `simd_ctpop`, `simd_simple_float_intrinsic`, feature-gated `gather`, `vector_ty`, and `simd_funnel_shift`. It uses `OperandRef`, `PlaceRef`, `Ty`, GCC `RValue`/`Type`, `TypeKind`, `BinOp`, and `InvalidMonomorphization` diagnostics.

## Control Flow

Control flow is a long intrinsic-name dispatch. It first handles special masks and splats, validates that the first ordinary argument is SIMD, branches through comparisons, byte/bit/count transforms, shuffle/extract/insert/select, pointer casts, numeric casts, arithmetic, bitmask generation, float builtins, gather/scatter, saturating arithmetic, reductions, and masked load/store before ending in an unsupported intrinsic panic.

## Dependencies

It depends on rustc ABI/type layout APIs, rustc_codegen_ssa SIMD helpers and diagnostics, libgccjit vector operations, and the backend's `Builder`, `CodegenCx`, and common integer/sign helpers. Several paths are compiled only with the `master` feature because they require newer libgccjit support.

## Integration Points

The file integrates with MIR intrinsic codegen, vector type construction in `type_` and `type_of`, builder operations for arithmetic/control flow, and the compile/run SIMD regression lists. It also directly affects tests that are still marked failing for generic SIMD, masked load/store, gather, casts, and bitmask behavior.

## Risks

Risks cluster around exact Rust SIMD semantics: lane counts and element types must be diagnosed correctly, GCC cannot represent pointer vectors directly, endian-sensitive bitmask layout must match rustc expectations, and feature-gated paths can diverge between patched and unpatched libgccjit. The final `unimplemented!` makes missing intrinsic coverage an ICE risk.

## Test and Build Signals

Signals include compiling Rust UI SIMD intrinsic tests, `tests/compile/simd-ffi.rs`, run tests involving 128-bit values, and reducing entries in `failing-ice-tests.txt`, `failing-ui-tests.txt`, and `failing-ui-tests12.txt` that mention `simd` or `masked-load-store`.
