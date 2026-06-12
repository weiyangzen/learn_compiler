# Research: sources/llvm-project/mlir/lib/Dialect/Arith/IR/ValueBoundsOpInterfaceImpl.cpp

## Purpose

This file implements external `ValueBoundsOpInterface` models for selected Arith operations. These models let value-bounds analysis translate Arith index computations and select operations into affine constraints over scalar index values or shaped value dimensions.

## Important APIs/data structures

The main exported API is `mlir::arith::registerValueBoundsOpInterfaceExternalModels(DialectRegistry &registry)`. It registers external models for `AddIOp`, `ConstantOp`, `SubIOp`, `MulIOp`, `FloorDivSIOp`, and `SelectOp`.

Each model derives from `ValueBoundsOpInterface::ExternalModel`. The core data structure is `ValueBoundsConstraintSet`, whose `getExpr`, `bound`, `populateConstraints`, and `populateAndCompare` methods are used to add affine equalities and inequalities.

## Control Flow

For simple arithmetic, each interface model asserts that the queried value is the operation result, obtains affine expressions for operands from the constraint set, and constrains the result. `AddIOp` adds `lhs + rhs`, `SubIOp` adds `lhs - rhs`, `MulIOp` adds `lhs * rhs`, and `FloorDivSIOp` adds `lhs.floorDiv(rhs)`. `ConstantOp` constrains integer constants to their literal integer value and ignores non-integer constants.

`SelectOpInterface` has shared logic for scalar index results and shaped value dimensions. If the condition is shaped, the model assumes element-wise selection and constrains the result dimension equal to the corresponding dimensions of true value, false value, and condition. For scalar conditions, it populates constraints for both arms, then uses `populateAndCompare` to check whether one arm is provably less than or equal to the other. If true <= false, it bounds the result between true and false. If false <= true, it bounds the result between false and true. This yields conservative interval-style constraints without needing to know the runtime condition.

The registration function adds a dialect extension that attaches the models when the Arith dialect is loaded into a context using a registry with this extension.

## Dependencies

The file depends on the Arith value-bounds interface implementation header, Arith IR, and `ValueBoundsOpInterface`. It is built as a separate library from the main Arith dialect, so clients must link and register it explicitly when they want these external models.

## Integration Points

`ArithDialect.cpp` declares promised `ValueBoundsOpInterface` implementations for some Arith ops, and this file provides the external models. Transformations or analyses using value bounds can call the registration function on their dialect registry to make these models available. The models are especially relevant to index arithmetic, shaped dimension reasoning, and affine constraint generation.

## Risks

`ValueBoundsConstraintSet::getExpr` can mutate the constraint system by adding columns. The `AddIOp` implementation explicitly stores operand expressions before combining them to avoid unspecified C++ evaluation order changing deterministic output; similar care is used in other models. Multiplication and floor division are only valid in the affine-expression forms supported by the constraint system; unsupported non-affine cases may limit usability. `SelectOp` shaped-condition handling adds equalities among result, both arms, and condition dimensions, which is suitable for shape dimensions but should not be confused with element values. Scalar select bounds are conservative and only tighten when arm ordering can be proven.

## Test/build signals

Build signals include compiling `MLIRArithValueBoundsOpInterfaceImpl` and linking it with `MLIRArithDialect` and `MLIRValueBoundsOpInterface`. Test signals should include registry-based attachment of external models, value-bound inference for add/sub/mul/floordiv/constants, deterministic constraint printing for add operands, scalar select bounds when true <= false or false <= true is provable, shaped select dimension constraints, and behavior when constants are non-integer or select arm ordering is unknown.
