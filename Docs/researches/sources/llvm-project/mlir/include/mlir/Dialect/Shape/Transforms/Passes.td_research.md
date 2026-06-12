# Research: sources/llvm-project/mlir/include/mlir/Dialect/Shape/Transforms/Passes.td

## Purpose
Defines Shape transform pass metadata for outlining shape computations, removing shape constraints, and lowering Shape dialect to a more Arith-convertible subset.

## Important APIs/data structures
- `OutlineShapeComputationPass` is a module pass that extracts shape computation into `shape.func` functions and populates `ShapeMappingAnalysis`.
- `RemoveShapeConstraintsPass` is a `func::FuncOp` pass replacing all `cstr_` ops with true witnesses.
- `ShapeToShapeLoweringPass` legalizes Shape dialect constructs to forms convertible to Arith.

## Control flow
TableGen emits pass declarations/registration. At runtime, outline-shape-computation removes inline shape reification from high-level IR while recording mapping information; later passes can operate on value computation and reconnect shape functions as needed.

## Dependencies
Depends on `PassBase.td` and the Shape dialect as a dependent dialect for outlining.

## Integration points
Used in pipelines where shape reification must be preserved across dialect conversion or temporarily removed from value computation. Integrates directly with `ShapeMappingAnalysis`.

## Risks
- Outlining must preserve correct value-to-shape-function mappings through later transformations.
- Removing constraints changes runtime assertion behavior.
- Shape-to-shape lowering must not destroy information needed by later shape or arith conversions.

## Test/build signals
Pass documentation and declaration generation validate TableGen. Functional tests should compare input/output IR for the outlining example class, verify mapping dumps, ensure no `cstr_` ops remain after removal, and check Shape-to-Shape lowering legality.
