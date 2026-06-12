# Research: sources/llvm-project/mlir/test/lib/Transforms/TestDialectConversion.cpp

## Purpose
Tests dialect conversion driven by generated PDLL patterns and a custom type converter.

## Important APIs/Data Structures
Defines `PDLLTypeConverter` with conversions from signless i64 to f64 and `UnrealizedConversionCastOp` materialization; `TestDialectConversionPDLLPass` uses `FrozenRewritePatternSet`, `ConversionTarget`, and `applyFullConversion`.
Local definitions observed: `PDLLTypeConverter`; `TestDialectConversionPDLLPass`.

## Control Flow
Initialization registers conversion PDL functions and generated PDLL patterns with a converter pointer; execution marks module/func/return legal, makes the test dialect dynamically legal via the converter, and runs full conversion.

## Dependencies
Depends on TestDialect, Func, PDL, PDLInterp, parser/pass infrastructure, and dialect conversion utilities.
Includes/imports observed: `TestDialect.h`; `mlir/Dialect/Func/IR/FuncOps.h`; `mlir/Dialect/PDL/IR/PDL.h`; `mlir/Dialect/PDLInterp/IR/PDLInterp.h`; `mlir/Parser/Parser.h`; `mlir/Pass/Pass.h`; `mlir/Pass/PassManager.h`; `mlir/Transforms/DialectConversion.h`; ....

## Integration Points
Registered as `test-dialect-conversion-pdll`; included in `MLIRTestTransforms` only when `MLIR_ENABLE_PDL_IN_PATTERNMATCH` enables generated conversion patterns.

## Risks
Dynamic legality depends on converter behavior; missing materializations or generated pattern mismatches lead to conversion failure.

## Test/Build Signals
Build requires `TestDialectConversionPDLLPatterns.h.inc`; tests should assert successful full conversion or pass failure diagnostics.

Source length: 95 lines.
