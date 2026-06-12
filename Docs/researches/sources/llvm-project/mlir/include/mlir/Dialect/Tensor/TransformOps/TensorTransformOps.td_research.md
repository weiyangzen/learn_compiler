# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tensor/TransformOps/TensorTransformOps.td

## Purpose
This TableGen file defines transform dialect operations that expose Tensor dialect rewrite patterns and tensor-specific transformation utilities.

## Important APIs and Data Structures
Pattern descriptor ops include `apply_patterns.tensor.decompose_concat`, `drop_redundant_insert_slice_rank_expansion`, `fold_tensor_empty`, `fold_tensor_subset_ops`, `fold_tensor_subset_ops_into_vector_transfers`, `merge_consecutive_insert_extract_slice`, `reassociative_reshape_folding`, `bubble_up_extract_slice`, and `rewrite_as_constant`. `MakeLoopIndependentOp` is a functional transform op over a payload handle with `num_loops` and returns a transformed handle. `TypeConversionCastShapeDynamicDimsOp` contributes type-converter materializations for tensor casts. `Transform_TensorPadOp` names `tensor.pad` as a concrete transform type.

## Control Flow
Pattern descriptor ops do not perform rewrites directly; they describe pattern sets to an enclosing transform apply-patterns operation. `MakeLoopIndependentOp` applies per target payload op, rewrites supported `tensor.empty` and `tensor.pad` values to remove loop-IV-dependent dimensions, and returns handles to replacement slice ops when rewrites occur. Type conversion ops populate materialization callbacks in type conversion infrastructure.

## Dependencies
The file includes transform dialect core definitions, transform interfaces/types, side-effect interfaces, and `OpBase.td`. The described pattern ops map to C++ populate functions in Tensor transforms headers and implementation files.

## Integration Points
These ops are the transform dialect surface for Tensor rewrite libraries. They integrate Tensor cleanup/folding patterns into scripted transformation pipelines and connect loop-independence rewrites to the helper APIs declared in Tensor transforms.

## Risks
Pattern descriptor names are part of user-visible transform IR; renaming them breaks scripts. The descriptions must stay aligned with the actual C++ pattern populations. `MakeLoopIndependentOp` is sensitive to dynamic bound analysis and must report silenceable failures accurately when induction variables cannot be eliminated.

## Test and Build Signals
Build signals are generated op declarations/definitions from TableGen. Test signals should include transform dialect parser/printer tests, application of every pattern descriptor, success/failure cases for `tensor.make_loop_independent`, and type-conversion materialization tests for cast-compatible tensor shapes.
