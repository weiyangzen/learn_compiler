# Research: sources/llvm-project/mlir/lib/Conversion/TosaToArith/TosaToArithPass.cpp

## Purpose
This file defines the TOSA-to-Arith conversion pass. It drives the rewrite patterns from `TosaToArith.cpp` under dialect conversion, making `tosa.const` illegal and optionally making `tosa.apply_scale` illegal when rescale lowering is requested.

## Important APIs/data structures
The pass class is `TosaToArith`, derived from generated `impl::TosaToArithPassBase`. It uses `RewritePatternSet`, `ConversionTarget`, `applyPartialConversion`, and pass options exposed by the generated base, notably `includeApplyRescale` and `use32Bit`.

## Control Flow
`runOnOperation` creates a conversion target, marks `tosa::ConstOp` illegal, marks the Arith dialect legal, and populates constant conversion patterns. If `includeApplyRescale` is set, it adds the apply-scale patterns and marks `tosa::ApplyScaleOp` illegal. The pass then runs partial conversion on the current operation and signals pass failure if any required conversion remains unresolved.

## Dependencies
The pass depends on the TOSA-to-Arith conversion header, Arith and TOSA dialect definitions, MLIR pattern infrastructure, and dialect conversion.

## Integration Points
The generated pass registration comes from `mlir/Conversion/Passes.h.inc`. Other TOSA conversion pipelines can schedule this pass after emitting `tosa.apply_scale` from quantized operations.

## Risks
The conversion is partial, so non-targeted TOSA operations may remain legal by omission unless specifically marked illegal. Correct option handling is important: marking `tosa.apply_scale` illegal without populating matching patterns would make the pass fail.

## Test/build signals
Build coverage requires the generated pass include and the `MLIRTosaToArith` target. Test signals should check pass option combinations, especially default constant-only conversion, apply-scale lowering with and without the 32-bit path, and pass failure on unsupported apply-scale rounding modes when the op is made illegal.
