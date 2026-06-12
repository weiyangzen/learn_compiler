# Research: sources/llvm-project/mlir/include/mlir/Conversion/VectorToXeGPU/VectorToXeGPU.h

## Purpose

This header declares the pass and pattern API for lowering Vector dialect operations to XeGPU operations.

## Important APIs and Data Structures

The generated pass declaration is selected with `GEN_PASS_DECL_CONVERTVECTORTOXEGPU`. The public API is `populateVectorToXeGPUConversionPatterns(RewritePatternSet &)`.

## Control Flow

Clients populate vector-to-XeGPU rewrite patterns or invoke the generated pass. The patterns convert eligible vector operations to XeGPU dialect operations.

## Dependencies

The header includes `mlir/IR/PatternMatch.h` and generated pass declarations. Semantic dependencies include Vector, XeGPU, memref, arith, and rewrite pattern infrastructure.

## Integration Points

This conversion feeds Intel Xe GPU-oriented lowering pipelines, followed by XeGPU-to-XeVM and XeVM-to-LLVM conversions.

## Risks

Only vector forms supported by XeGPU should be rewritten. Mismatched lowering can create XeGPU IR unsupported by later XeVM conversion.

## Test and Build Signals

Build signals include generated pass and pattern API compilation. Test signals include vector operations becoming XeGPU operations and then continuing through XeGPU-to-XeVM pipelines.
