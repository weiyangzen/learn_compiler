# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tosa/Utils/ConversionUtils.h

## Purpose
Declares helper functions and templates used when lowering other IR into TOSA or constructing TOSA operations with inferred shapes.

## Important APIs/Data Structures
Utility APIs include `getNParallelLoopsAttrs`, `condenseValues`, clamp helpers for float and integer values, `validIntegerRange`, dynamic batch checking, rank equalization, shape-aware op creation, permutation application, TOSA const shape creation, MLIR/TOSA shape conversion, constant shape extraction, dense integer attribute conversion, scatter index uniqueness checks, and dense resource extraction.

The central templates are `createOpAndInferShape` and public `CreateOpAndInferShape`, which build a TOSA op, invoke `InferShapedTypeOpInterface` when present, and reconcile inferred shape knowledge with requested result type using `ValueKnowledge`.

## Control Flow
`checkHasDynamicBatchDims` scans shaped operands for dynamic dimensions, permits only a dynamic leading batch dimension, and emits match failures otherwise. `CreateOpAndInferShape` handles same-rank elementwise operations by inserting reshape/equalization where possible before creating the op. It has special cases for binary ops, arithmetic right shift, and select-like ternary ops. Shape inference then updates the result type conservatively.

## Dependencies
Depends on arith, tensor, TOSA shape utilities, structured ops utilities, dialect resource blobs, implicit-location builders, pattern rewriting, and MLIR infer-type interfaces.

## Integration Points
Used by conversion patterns that need to create legal TOSA while preserving or improving shape information. It integrates with TOSA op traits such as `SameOperandsAndResultRank`, with `ShapeUtils.h`'s `ValueKnowledge`, and with tensor `DimOp` for dynamic batch dimensions.

## Risks
Templates infer behavior from argument count and exact argument types, so new op signatures may bypass rank equalization. Incorrect shape joins can overstate static knowledge. `applyTOSAPermutation` assumes valid permutations and does not check bounds. Dense resource extraction must validate raw buffers before returning typed views.

## Test/Build Signals
Compile signals are template instantiations from conversion code. Behavioral tests should cover broadcast rank equalization, inferred result type refinement, dynamic batch acceptance/rejection, permutation results, scatter duplicate detection, and dense-resource constant handling.
