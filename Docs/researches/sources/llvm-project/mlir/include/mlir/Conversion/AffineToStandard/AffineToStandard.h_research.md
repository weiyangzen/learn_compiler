# Research: sources/llvm-project/mlir/include/mlir/Conversion/AffineToStandard/AffineToStandard.h

## Purpose
Convert Affine to Standard dialect. It declares public conversion pass, pattern population, type conversion, or helper APIs for the `AffineToStandard` conversion component.

## Important APIs/Data Structures
- Includes: `mlir/Support/LLVM.h`, `mlir/Conversion/Passes.h.inc`.
- Classes/structs: `Location`, `OpBuilder`, `Pass`, `RewritePattern`, `RewritePatternSet`, `Value`, `ValueRange`, `AffineForOp`.
- Enums and typedef-style aliases: none declared directly.
- Functions and generated declarations: `populateAffineToStdConversionPatterns`, `populateAffineToVectorConversionPatterns`, `lowerAffineLowerBound`, `lowerAffineUpperBound`, `MLIR_CONVERSION_AFFINETOSTANDARD_AFFINETOSTANDARD_H`, `GEN_PASS_DECL_LOWERAFFINEPASS`.

## Control Flow
Conversion flow starts when a pass or driver constructs a conversion target/type converter, calls the declared population helpers, and lets dialect conversion apply the generated rewrite patterns. This header contributes declarations such as `populateAffineToStdConversionPatterns`, `populateAffineToVectorConversionPatterns`, `lowerAffineLowerBound`, `lowerAffineUpperBound`, `Location`, `OpBuilder`, `Pass`, `RewritePattern`, `RewritePatternSet`, `Value`, plus 2 more to that pipeline.

## Dependencies
It depends on headers `mlir/Support/LLVM.h`, `mlir/Conversion/Passes.h.inc`; namespace use centers on `mlir`, `affine`.

## Integration Points
Integrated by MLIR conversion pass registration, `AffineToStandard` library builds, and downstream tools that populate rewrite patterns or create conversion passes.

## Risks
- generated pass declarations must stay synchronized with TableGen pass records
- conversion helper signatures affect many rewrite patterns and legalization paths

## Test/Build Signals
- header guard `MLIR_CONVERSION_AFFINETOSTANDARD_AFFINETOSTANDARD_H` protects repeated inclusion
- successful build requires generated `Passes.h.inc` declarations to exist
- dialect conversion tests should verify pass registration and pattern legality
