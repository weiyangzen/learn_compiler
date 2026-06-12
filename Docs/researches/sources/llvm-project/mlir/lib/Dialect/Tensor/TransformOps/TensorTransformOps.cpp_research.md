# Research: sources/llvm-project/mlir/lib/Dialect/Tensor/TransformOps/TensorTransformOps.cpp

## Purpose

This file implements Tensor-specific Transform dialect operations and extension registration. It exposes pattern-population transform ops, replacement tracking for cast-like Tensor ops, type-conversion materializations using `tensor.cast`, and a transform op for making selected tensor ops loop-independent.

## Important APIs/data structures

- `registerFindPayloadReplacementOpInterfaceExternalModels` attaches `FindPayloadReplacementOpInterface` models to `CollapseShapeOp`, `ExpandShapeOp`, `ExtractSliceOp`, `InsertSliceOp`, and `ReshapeOp`.
- `Apply...PatternsOp::populatePatterns` methods delegate to Tensor transform pattern population functions.
- `TypeConversionCastShapeDynamicDimsOp::populateTypeMaterializations` adds source and target materializations that emit `tensor::CastOp`.
- `MakeLoopIndependentOp::applyToOne` rewrites `tensor.pad` or `tensor.empty` using `tensor::buildIndependentOp`.
- `TensorTransformDialectExtension` declares generated affine and tensor dialects and registers generated transform op classes.

## Control flow

Replacement interfaces tell the transform dialect how to follow payload replacements through cast-like slice and reshape operations. Pattern application ops are thin adapters: each method adds the corresponding Tensor rewrite pattern set. Rewrite-as-constant patterns choose either a one-use default control function or an aggressive always-fold control function.

The type-conversion op installs materializations that accept one input, check shape/static-information constraints when required, verify `tensor.cast` compatibility, and build a cast. `MakeLoopIndependentOp` walks up a requested number of enclosing `scf.for` loops, collects induction variables, dispatches to Tensor utility builders for `PadOp` or `EmptyOp`, emits silenceable failures for unsupported targets or missing loops, and replaces the payload op on success.

Finally, registration adds a transform dialect extension that registers generated Tensor transform ops.

## Dependencies

The file depends on Affine and SCF dialects, Tensor IR, Tensor transform pattern declarations, Tensor utils, Transform dialect interfaces, IR builders, and dialect conversion `TypeConverter`.

## Integration points

- Transform scripts can use the Tensor-specific apply-pattern ops to drive canonicalization/lowering steps.
- Transform payload tracking can walk through cast-like extract/insert slices and reshape-like operations.
- Type conversion pipelines can materialize Tensor shape casts.
- Loop-independence transformations integrate with `tensor::buildIndependentOp` utility logic for pad and empty.
- Generated `TensorTransformOps.cpp.inc` provides the actual op class definitions and op list.

## Risks

- Replacement tracking only follows `ExtractSliceOp` and `InsertSliceOp` when Tensor utils classify them as cast-like; missing a case can make transform handles lose payloads.
- Source materialization optionally rejects casts that do not preserve static information; changing `ignore_dynamic_info` semantics can affect conversion legality.
- `MakeLoopIndependentOp` only supports `tensor.pad` and `tensor.empty`, and depends on the requested number of enclosing `scf.for` loops being present.
- Pattern population functions live in other Tensor transform files; link or registration drift can make transform ops compile but fail to apply expected patterns.

## Test/build signals

Build signals are successful compilation of `MLIRTensorTransformOps` and generated transform op includes. Test signals should include transform dialect scripts applying each Tensor pattern op, replacement tracking through cast-like slices and reshapes, type conversion with and without dynamic-info checks, and `make_loop_independent` on supported and unsupported payloads.
