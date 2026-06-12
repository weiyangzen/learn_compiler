# Research: sources/llvm-project/mlir/include/mlir/Dialect/Tosa/IR/TosaShapeOps.td

## Purpose
Defines the TOSA shape operation subset. These operations manipulate `!tosa.shape<N>` values used to express dynamic or computed shape operands for TOSA ops.

## Important APIs/Data Structures
The key traits are `TosaShapeOperator` and `TosaShapeOperatorWithSameRanks`, both native op traits in `mlir::OpTrait::tosa`. `Tosa_ShapeOp` is the base class for shape ops and assigns standard profile/extension availability plus a functional assembly format. `Tosa_ElementwiseShapeOp` adds same-rank constraints.

Defined operations include `add_shape`, `concat_shape`, `const_shape`, `dim`, `div_ceil_shape`, `div_floor_shape`, `exp2_shape`, `log2_ceil_shape`, `log2_floor_shape`, `max_shape`, `min_shape`, `mod_shape`, `mul_shape`, `slice_shape`, `sub_shape`, and `assert_equal_shape`.

## Control Flow
The file is declarative. Generated ops use verifier and folder hooks where requested. Elementwise shape ops operate component-wise on equal-rank shape values. `concat_shape` and `slice_shape` have custom verifier hooks. `dim` extracts a rank-one shape from a tensor dimension. `assert_equal_shape` has no result and verifies equality or broadcast compatibility based on its attribute.

## Dependencies
It includes MLIR op base, side-effect, infer-type, loop-like, and TOSA interfaces plus `TosaTypesBase.td` and `TosaOpBase.td`. It relies on `Tosa_Shape`, rank-specific shape constraints, and tensor constraints from the type base file.

## Integration Points
These ops are included into `TosaOps.td`, so they are generated with the rest of the TOSA dialect. Shape inference, canonicalization, and TOSA shape folding passes depend on these operations to model shape expressions. `tosa-infer-shapes` can optionally fold these expressions.

## Risks
Shape ops are enabled by the `EXT-SHAPE` extension except for `const_shape`, which has no extension requirement. Incorrect rank verification or folding can corrupt result tensor types. Since shape values are index-based and may represent dynamic dimensions, folding must preserve unknown and invalid cases carefully.

## Test/Build Signals
Build signals are generated operation declarations/definitions and verifier/folder implementation matches. Tests should cover parser/printer behavior, folder results for constant shape operands, verifier failures for mismatched ranks, and shape-inference pass behavior with and without shape-expression folding.
