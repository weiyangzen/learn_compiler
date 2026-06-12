# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/IR/DotProductOps.cpp

## Purpose

`DotProductOps.cpp` implements availability and verification support for SPIR-V dot product operations, including integer dot-product variants and bfloat16 dot products.

## Important APIs/data structures

- `DotOp::getExtensions()`, `getCapabilities()`, `getMinVersion()`, and `getMaxVersion()` model availability for scalar/vector dot products, including `SPV_KHR_bfloat16`.
- `verifyIntegerDotProduct()` validates operand/result type constraints for integer dot-product operations.
- Integer dot-product availability helpers select extensions and capabilities based on packed vector formats and signedness.
- Key enums and attributes include SPIR-V `Version`, `Extension`, `Capability`, integer packing/sign interpretation attributes, and MLIR integer/vector types.

## Control Flow

Availability methods return base SPIR-V version ranges and add bfloat16 extension/capability requirements when the dot result is bfloat16. Integer dot-product verification checks operand element widths, packed vs non-packed forms, signedness interpretation, and accumulator/result compatibility. Operation-specific `getCapabilities()` methods derive required capabilities from the input interpretation and operand/result shapes.

## Dependencies

The file depends on generated SPIR-V ops, `SPIRVOpUtils.h`, `SPIRVParsingUtils.h`, and LLVM `formatv` utilities for diagnostics.

## Integration Points

These methods back generated dot-product op declarations and feed SPIR-V availability analysis. They integrate with target-environment validation through returned version, extension, and capability requirements.

## Risks

Integer dot-product legality depends on detailed SPIR-V packed operand and signedness rules; mismatched capability derivation can admit IR that a target cannot consume. BFloat16 dot product availability is conditional on result type, so type changes must keep availability logic synchronized.

## Test/build signals

Tests should cover regular dot availability, bfloat16 extension/capability requirements, integer dot-product verifier failures for bad widths or packed forms, and capability selection for signed/unsigned/mixed interpretations. Build signal is successful compilation into the SPIR-V dialect library.
