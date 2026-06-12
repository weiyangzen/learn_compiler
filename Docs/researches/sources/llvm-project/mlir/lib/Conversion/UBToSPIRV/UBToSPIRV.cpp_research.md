# Research: sources/llvm-project/mlir/lib/Conversion/UBToSPIRV/UBToSPIRV.cpp

## Purpose
This file lowers UB dialect operations to SPIR-V dialect operations using SPIR-V type conversion and target legality.

## Important APIs/data structures
The key patterns are `PoisonOpLowering` and `UnreachableOpLowering`. The pass class is `UBToSPIRVConversionPass`, derived from generated `impl::UBToSPIRVConversionPassBase`. The public population function is `mlir::ub::populateUBToSPIRVConversionPatterns`.

## Control Flow
`PoisonOpLowering` converts the UB result type through the SPIR-V type converter and replaces the op with `spirv::UndefOp`. `UnreachableOpLowering` replaces `ub.unreachable` with `spirv::UnreachableOp`. The pass looks up the SPIR-V target environment or uses the default, creates a `SPIRVConversionTarget` and `SPIRVTypeConverter`, populates UB patterns, and applies partial conversion.

## Dependencies
The file depends on SPIR-V IR, SPIR-V conversion utilities, UB IR, pass infrastructure, and generated pass declarations.

## Integration Points
This conversion is intended to run as part of SPIR-V lowering flows where UB operations must be eliminated or expressed in SPIR-V terms.

## Risks
`spirv.UndefOp` and converted types must be legal for the active target environment. If a UB poison result type cannot be converted, the pattern fails and the pass may fail when the op remains illegal.

## Test/build signals
Tests should verify `ub.poison` to `spirv.UndefOp`, `ub.unreachable` to `spirv.UnreachableOp`, failure on non-convertible result types, and target-env-sensitive legality.
