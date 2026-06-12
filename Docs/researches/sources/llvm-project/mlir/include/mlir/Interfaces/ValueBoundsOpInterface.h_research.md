# Research: sources/llvm-project/mlir/include/mlir/Interfaces/ValueBoundsOpInterface.h

## Purpose
This header declares the C++ support layer for MLIR value bounds inference. It provides a constraint-set helper that computes bounds for index values and shaped value dimensions by walking backward through IR and asking operations to populate affine constraints.

## Important APIs/Data Structures
- `HyperrectangularSlice` stores mixed offsets, sizes, and strides and can be built from offset/size/stride-style ops.
- `ValueBoundsOptions` controls closed upper bounds and whether non-index integer types are accepted.
- `ValueDimList` maps affine operands to either index SSA values or shaped value dimensions.
- `ValueBoundsConstraintSet` owns a `FlatLinearConstraints` system, worklist, value/dimension column maps, and a `Builder`.
- Nested types `BoundBuilder` and `Variable` provide a user-facing DSL for adding bounds and querying affine variables.

## Control Flow
Interface implementations add constraints by calling `cstr.bound(value)[dim] <= expr`, `==`, and related operators. Static `computeBound` and comparison APIs create a constraint set, traverse producer IR until a stop condition is met, populate constraints using `ValueBoundsOpInterface`, and solve the requested affine bound or relation. Worklist processing inserts new variables as expressions reference additional values or dimensions.

## Dependencies
The header depends on `FlatLinearValueConstraints`, core IR builder and value classes, destination-style interfaces, LLVM set/vector utilities, RTTI support, and the generated `ValueBoundsOpInterface.h.inc`. It also references `OffsetSizeAndStrideOpInterface` for slice construction.

## Integration Points
Shape reasoning, tensor subset analysis, loop hoisting, bufferization, and canonicalization can call `computeConstantBound`, `computeDependentBound`, `computeIndependentBound`, `compare`, `areEqual`, `areOverlappingSlices`, and `areEquivalentSlices`. Ops that implement the TableGen interface provide the per-op constraints consumed by this helper.

## Risks
All cached data becomes invalid after mutating existing IR, as documented in the header. Stop conditions directly shape precision and termination. Allowing integer types assumes no overflow and can be unsound if used for wrapping arithmetic. Slice overlap/equivalence returning `failure` must be treated as unknown, not false.

## Test/Build Signals
Tests should cover constant bounds, dependent and independent bounds, equality and strong comparison, slice overlap/equivalence, dynamic dimensions, entry block arguments, and conservative behavior when constraints are unknown. Build signals include generated interface inclusion and successful compilation against Presburger constraint APIs.
