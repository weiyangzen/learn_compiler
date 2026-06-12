# Research: sources/llvm-project/mlir/lib/Dialect/Tosa/Transforms/TosaDowngrade1p1To1p0.cpp

## Purpose
Implements a best-effort MLIR function pass that rewrites selected TOSA 1.1 constructs into forms accepted by TOSA 1.0. The file currently targets boolean/f32 casts and boolean gather/scatter cases by routing them through `i8` tensors.

## Important APIs/data structures
- `TosaDowngrade1p1To1p0Pass` is the generated pass adapter over `func::FuncOp`.
- `BoolFp32CastRewrite`, `BoolGatherRewrite`, and `BoolScatterRewrite` are `OpRewritePattern` implementations.
- Uses tensor element-type cloning through `cast<TensorType>(...).clone(...)` to preserve shapes while changing element types.

## Control Flow
The pass builds a `RewritePatternSet`, freezes it, and applies it greedily to the current function. Each pattern first checks for the exact TOSA 1.1-only type combination, constructs `tosa.cast` wrappers to and from `i8`, replaces the original op, and returns failure for non-target cases.

## Dependencies
Depends on TOSA pass declarations, `func::FuncOp`, MLIR pattern rewriting, and `applyPatternsGreedily`. It assumes the TOSA op definitions expose accessors such as `getInput`, `getValues`, `getIndices`, and `getValuesOut`.

## Integration Points
Runs before TOSA 1.0 validation so later validators can reject any unhandled 1.1 feature. Integrates with pass registration generated from `Passes.h.inc` and with generic MLIR greedy rewrite infrastructure.

## Risks
The rewrites assume tensor-typed results and use unchecked `cast<TensorType>`, so non-tensor forms would assert rather than gracefully fail. It covers only a narrow subset of downgrade cases, and the file explicitly relies on downstream validation for remaining incompatibilities.

## Test/build signals
Build coverage comes from compiling the TOSA transforms library and generated pass declarations. Behavioral tests should check f32-to-bool/bool-to-f32 casts, bool gather, bool scatter, and no-op behavior for already-compatible types, followed by TOSA 1.0 validation.
