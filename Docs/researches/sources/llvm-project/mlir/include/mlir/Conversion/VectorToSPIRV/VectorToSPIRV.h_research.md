# Research: sources/llvm-project/mlir/include/mlir/Conversion/VectorToSPIRV/VectorToSPIRV.h

## Purpose

This header declares pattern population APIs for lowering Vector dialect operations to SPIR-V operations, including integer dot-product recognition.

## Important APIs and Data Structures

The APIs are `populateVectorToSPIRVPatterns(const SPIRVTypeConverter &, RewritePatternSet &)` and `populateVectorReductionToSPIRVDotProductPatterns(RewritePatternSet &)`. Important structures are `SPIRVTypeConverter` and `RewritePatternSet`.

## Control Flow

Clients populate general Vector-to-SPIR-V patterns using a SPIR-V type converter. They may also populate specialized patterns that recognize reductions of multiply-extended operands with optional accumulator and lower them to SPIR-V integer dot-product operations.

## Dependencies

The header includes `mlir/Transforms/DialectConversion.h`. Semantic dependencies include Vector, SPIR-V, UB dialect support for some vector lowering paths, and SPIR-V target capabilities for dot products.

## Integration Points

These APIs back the `convert-vector-to-spirv` pass declared in `VectorToSPIRVPass.h` and are used in GPU/SPIR-V pipelines.

## Risks

SPIR-V vector type and capability restrictions are target-dependent. Dot-product pattern matching must preserve signedness, extension, accumulator, and reduction semantics.

## Test and Build Signals

Build signals include pattern API compilation. Test signals include vector operations converting to SPIR-V and integer dot-product reductions becoming SPIR-V dot-product ops when legal.
