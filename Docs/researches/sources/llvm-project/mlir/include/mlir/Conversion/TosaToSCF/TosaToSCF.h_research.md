# Research: sources/llvm-project/mlir/include/mlir/Conversion/TosaToSCF/TosaToSCF.h

## Purpose

`TosaToSCF.h` declares the pass, pattern API, and pipeline helper for lowering TOSA control-flow operations to the SCF dialect.

## Important APIs and Data Structures

The generated declaration is selected with `GEN_PASS_DECL_TOSATOSCFPASS`. Public APIs are `tosa::populateTosaToSCFConversionPatterns(RewritePatternSet *)` and `tosa::addTosaToSCFPasses(OpPassManager &)`. Important structures include `RewritePatternSet` and `OpPassManager`.

## Control Flow

Clients can populate conversion patterns directly or append the standard TOSA-to-SCF pass sequence to an operation pass manager. The pass lowers TOSA control-flow operations to equivalent SCF operations.

## Dependencies

Direct dependencies are MLIR pass infrastructure and generated declarations. Semantic dependencies include TOSA, Tensor, SCF, rewrite patterns, and pass-manager pipeline construction.

## Integration Points

This conversion complements TOSA-to-Arith, TOSA-to-Tensor, and TOSA-to-Linalg by handling control-flow constructs in broader TOSA lowering pipelines.

## Risks

Control-flow lowering must preserve region execution, yielded values, and tensor/control dependencies. The dependent dialect string in `Passes.td` names tensor and SCF together, so generated dependency handling should be checked for correctness.

## Test and Build Signals

Build signals include generated pass declarations and helper linkage. Test signals include TOSA conditional/loop-like control flow becoming SCF IR with correct values and region structure.
