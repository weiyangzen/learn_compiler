# Research: sources/llvm-project/mlir/lib/Conversion/TosaToSCF/TosaToSCFPass.cpp

## Purpose
This file defines the pass wrapper for converting selected TOSA operations to SCF and Tensor dialect operations.

## Important APIs/data structures
The pass class is `TosaToSCF`, derived from generated `impl::TosaToSCFPassBase`. It uses `ConversionTarget`, `RewritePatternSet`, `applyPartialConversion`, and the public pipeline helper `mlir::tosa::addTosaToSCFPasses`.

## Control Flow
`runOnOperation` marks Tensor and SCF dialects legal, marks `tosa::IfOp`, `tosa::ScatterOp`, and `tosa::WhileOp` illegal, and marks unknown operations dynamically legal. It populates patterns from `populateTosaToSCFConversionPatterns`, applies partial conversion, and signals failure if illegal ops remain. `addTosaToSCFPasses` schedules the pass nested on `func::FuncOp`.

## Dependencies
The pass depends on Func, SCF, Tensor, TOSA IR, pattern rewriting, pass manager support, and dialect conversion.

## Integration Points
This pass is intended for function-level TOSA pipelines that need to normalize TOSA graph control flow before lower-level dialect conversions.

## Risks
Because unknown operations are legal, the pass does not prove full TOSA elimination. Adding new TOSA control-flow operations requires updating both the pass target and pattern implementation.

## Test/build signals
Tests should verify the nested pass pipeline helper, successful partial conversion of the three illegal ops, and pass failure if one of those ops cannot be rewritten.
