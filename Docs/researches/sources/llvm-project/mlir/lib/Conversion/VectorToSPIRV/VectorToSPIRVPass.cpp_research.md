# Research: sources/llvm-project/mlir/lib/Conversion/VectorToSPIRV/VectorToSPIRVPass.cpp

## Purpose

This file defines the pass that applies Vector-to-SPIR-V conversion patterns to an operation. It wires together the SPIR-V target environment, SPIR-V type converter, Vector conversion patterns, and UB-to-SPIR-V fallback patterns under partial dialect conversion.

## Important APIs/data structures

- `ConvertVectorToSPIRVPass` derives from the generated `ConvertVectorToSPIRVPassBase`.
- `runOnOperation` is the pass body.
- `spirv::lookupTargetEnvOrDefault` provides the target environment attribute used by both legality and type conversion.
- `SPIRVConversionTarget::get` creates the conversion target.
- `SPIRVTypeConverter` performs type conversion according to the target environment.
- `populateVectorToSPIRVPatterns` and `ub::populateUBToSPIRVConversionPatterns` populate the rewrite set.

## Control Flow

The pass obtains the current operation and target SPIR-V environment. It creates a SPIR-V conversion target and type converter, explicitly marks `UnrealizedConversionCastOp` legal as a bridge for types outside this pass's scope, and collects rewrite patterns. It then adds Vector-to-SPIR-V patterns and UB-to-SPIR-V patterns. Finally, it calls `applyPartialConversion`; failure signals pass failure.

## Dependencies

The file depends on the public Vector-to-SPIR-V conversion header, UB-to-SPIR-V conversion patterns, SPIR-V dialect and conversion support, UB dialect ops, dialect conversion infrastructure, and generated pass definitions from `mlir/Conversion/Passes.h.inc`.

## Integration Points

The pass is the packaged pipeline entry point for converting Vector dialect operations to SPIR-V dialect operations. It integrates with target-environment attributes already present on the operation and leaves non-converted bridging material as `UnrealizedConversionCastOp` rather than importing broad patterns for unrelated dialects.

## Risks

- Because conversion is partial, unsupported Vector operations may remain if they are legal under the target; unexpected illegal leftovers cause pass failure.
- Legalizing `UnrealizedConversionCastOp` prevents this pass from needing all producer/consumer conversions, but it can defer type-cleanup problems to later passes.
- UB-to-SPIR-V is included for folds such as poison to undef; removing it can make otherwise expected vector poison cases fail.
- Target-environment changes can alter type legality and pattern applicability.

## Test/build signals

Pass tests should check that target environment lookup, type conversion, Vector patterns, and UB patterns work together under `applyPartialConversion`. Build signals include generated pass definition availability, linkage with `MLIRUBToSPIRV`, and successful construction of SPIR-V conversion target/type converter APIs.
