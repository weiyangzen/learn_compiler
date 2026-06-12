# Research: sources/llvm-project/mlir/lib/Conversion/IndexToSPIRV/IndexToSPIRV.cpp

## Purpose
This file converts Index dialect operations to SPIR-V dialect operations.

## Important APIs/data structures
It defines one-to-one `spirv::ElementwiseOpPattern` aliases for arithmetic, bitwise, shift, min/max, div, and remainder ops. Custom patterns handle bool/integer constants, signed/unsigned ceil division, signed floor division, casts, comparisons, and `index.sizeof`. The public population API is `index::populateIndexToSPIRVPatterns`.

## Control Flow
Constants are emitted as `spirv.ConstantOp`, truncating integer values to the target index bitwidth. Signed/unsigned division lowering mirrors Index-to-LLVM formulas using SPIR-V arithmetic, logical, comparison, and select ops. Casts canonicalize IndexType to the SPIR-V index type and use `SConvertOp` or `UConvertOp` only when needed. Comparisons switch each Index predicate to the corresponding SPIR-V integer comparison op. The pass builds a `SPIRVConversionTarget`, allows `UnrealizedConversionCastOp`, marks SPIR-V legal and Index illegal, then applies partial conversion.

## Dependencies
The file depends on Index dialect, SPIR-V dialect, SPIR-V conversion target/type converter, and the local SPIRV common elementwise pattern helper.

## Integration Points
It is usable as a standalone pass and as a pattern population hook for larger SPIR-V lowerings that need Index dialect cleanup.

## Risks
Only the listed Index ops are covered. Index constants and `sizeof` depend on target index bitwidth. Signed division formulas must match Index dialect semantics despite SPIR-V integer op behavior.

## Test/build signals
Tests should cover each Index op category, 32-bit versus 64-bit index conversion, division sign edge cases, comparison predicates, cast no-op cases, and failure when Index ops remain after partial conversion.
