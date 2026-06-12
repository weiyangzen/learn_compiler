# Research: sources/llvm-project/mlir/lib/Conversion/TosaToLinalg/TosaToLinalgNamedPass.cpp

## Purpose
This file defines the pass that converts selected TOSA operations to Linalg named operations. It targets only operations with direct named Linalg equivalents or near-equivalents while allowing the rest of TOSA to remain for later passes.

## Important APIs/data structures
The pass class is `TosaToLinalgNamed`, derived from generated `impl::TosaToLinalgNamedBase`. It uses `TypeConverter`, `ConversionTarget`, `RewritePatternSet`, and `applyFullConversion`. The externally visible constructor API is `mlir::tosa::createTosaToLinalgNamed`.

## Control Flow
The pass registers dependent dialects, creates TOSA type conversions, marks Linalg, TOSA, Tensor, and SCF dialects legal, then explicitly marks `tosa.conv2d`, `tosa.conv3d`, `tosa.depthwise_conv2d`, `tosa.max_pool2d`, `tosa.avg_pool2d`, `tosa.matmul`, and `tosa.transpose` illegal. It copies the `preferConv2DKernelLayoutHWCF` option into `TosaToLinalgNamedOptions`, populates named conversion patterns, and applies full conversion to the current function-like operation.

## Dependencies
The pass depends on Arith, Func, Linalg, Math, SCF, Tensor, TOSA IR, TOSA transform pass declarations, pattern rewriting, pass manager support, and dialect conversion.

## Integration Points
It is scheduled by the TOSA-to-Linalg pipeline before the generic TOSA-to-Linalg pass, so named operations are preferred where available and remaining TOSA ops can be converted later.

## Risks
Because the TOSA dialect is legal except for selected ops, adding a new named converter requires updating the illegal-op list. Full conversion will fail if a selected op cannot match due to static-shape, zero-point, or type limitations.

## Test/build signals
Tests should exercise the pass option for Conv2D layout preference, verify that selected TOSA ops are removed, and ensure unsupported selected forms produce pass failure rather than silently remaining.
