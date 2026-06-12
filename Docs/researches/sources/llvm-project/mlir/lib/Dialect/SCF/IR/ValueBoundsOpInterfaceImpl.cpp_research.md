# Research: sources/llvm-project/mlir/lib/Dialect/SCF/IR/ValueBoundsOpInterfaceImpl.cpp

## Purpose

`ValueBoundsOpInterfaceImpl.cpp` attaches external `ValueBoundsOpInterface` models to selected SCF operations. These models let MLIR's value-bounds constraint solver derive affine constraints for SCF induction variables, loop-carried index values, shaped-value dimensions, forall outputs, and if results.

## Important APIs/data structures

- `registerValueBoundsOpInterfaceExternalModels()` registers all external models through a `DialectRegistry` extension.
- `getTripCountExpr()` creates `(ub - lb).ceilDiv(step)` as an affine trip-count expression in a `ValueBoundsConstraintSet`.
- `populateIVBounds()` adds lower, strict upper, and computed last-iteration bounds for an induction variable.
- `ForOpInterface` models `scf.for` induction variables, iter args, op results, and shaped dimensions.
- `ForallOpInterface` models `scf.forall` thread indices and output/result dimensions.
- `IfOpInterface` models `scf.if` results by bounding them between then/else yielded values when one can be proven less than or equal to the other.

## Control Flow

The `scf.for` model first detects whether the queried value is the induction variable. If so, it adds `lb <= iv`, `iv < ub`, and a computed upper bound based on the last reachable stepped value. For loop-carried values and results, `populateIterArgBounds()` maps a block argument or op result to its corresponding init arg and yielded value.

For shaped values in `scf.for`, if the yielded dimension is proven equal to the loop iter-arg dimension, the queried dimension is constrained to equal the init-arg dimension. For scalar index results, the model can also derive a linear recurrence form: result equals init plus trip count times the per-iteration advance, when that expression is representable.

The `scf.forall` model treats index values as induction variables and applies the same bound population over each mixed lower/upper/step triple. For shaped output block arguments and results, it directly equates dimensions with the corresponding output operand dimensions because forall outputs preserve destination shapes.

The `scf.if` model looks at the yielded value for the queried result in the then and else branches. If the solver can prove `then <= else`, it bounds the result between them; if it can prove the reverse, it bounds the result in the opposite order. The same logic applies to shaped dimensions and scalar index values.

## Dependencies

- `mlir/Dialect/SCF/IR/SCF.h` supplies `ForOp`, `ForallOp`, `IfOp`, yield helpers, and mixed bound accessors.
- `mlir/Interfaces/ValueBoundsOpInterface.h` supplies the external model base and `ValueBoundsConstraintSet`.
- The implementation relies on affine expressions and the constraint set's `getExpr`, `bound`, and `populateAndCompare` APIs.

## Integration Points

- `SCFDialect::initialize()` in `SCF.cpp` promises a `ValueBoundsOpInterface` implementation for `ForOp`; this file fulfills that model and also attaches models to `ForallOp` and `IfOp`.
- Shape and index analysis can call into these models during bounds inference, canonicalization, tiling, and bufferization-adjacent reasoning.
- The models depend on SCF region conventions: `scf.for` iter args follow induction variables, `scf.yield` operands align with iter args/results, and `scf.if` then/else yields align with op results.

## Risks

- The recurrence expression for `scf.for` only applies to scalar index op results and assumes the solver can represent the yielded-minus-iter advance. Nonlinear or changing tensor dimensions are intentionally skipped.
- `populateIVBounds()` keeps both `iv < ub` and a computed stepped upper bound because multiplying constraint dimensions is unsupported; removing either constraint would weaken or misrepresent the model.
- The forall index path asserts that index values are induction variables. Calling it for an unexpected block argument would indicate an invalid use of the interface.
- IfOp bounds are opportunistic: when neither branch order can be proven, no constraints are added.

## Test/build signals

- Build requires the SCF dialect and ValueBounds interface libraries to be linked into the SCF IR/interface target.
- Unit or integration tests should query value bounds for `scf.for` induction variables, loop-carried unchanged tensor dimensions, simple linear iter-arg index recurrences, forall thread indices, forall output dimensions, and if results with ordered branch yields.
- Negative tests should include changing loop-carried tensor dimensions and unordered if branch values, where the model should avoid adding invalid constraints.
