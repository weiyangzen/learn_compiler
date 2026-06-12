# Research: sources/llvm-project/mlir/include/mlir/Dialect/ArmSVE/Transforms/Transforms.h

## Purpose
Declares ArmSVE rewrite pattern population and LLVM export target configuration helpers.

## Important APIs/Data Structures
`populateArmSVELegalizeForLLVMExportPatterns`, `populateLowerContractionToSVEI8MMPatterns`, `populateLowerContractionToSVEBFMMLAPatterns`, and `configureArmSVELegalizeForExportTarget` are the public entry points.

## Control Flow
Conversion setup creates an LLVM type converter and conversion target, calls this header's helpers to mark ArmSVE legality and add rewrite patterns, then applies conversion or pattern rewrites.

## Dependencies
It forward-declares `LLVMConversionTarget`, `LLVMTypeConverter`, and `RewritePatternSet`, depending on LLVM dialect conversion infrastructure at implementation time.

## Integration Points
This is the bridge between ArmSVE dialect operations, vector contraction lowering, and LLVM export conversion.

## Risks
Legalization patterns must match the ops defined in `ArmSVE.td`; target configuration that is too permissive can let illegal ArmSVE ops escape to LLVM export.

## Test/Build Signals
Build signals are transform/conversion library compilation. Test signals include successful lowering of SVE vector operations and matrix contraction patterns to LLVM-compatible IR.
