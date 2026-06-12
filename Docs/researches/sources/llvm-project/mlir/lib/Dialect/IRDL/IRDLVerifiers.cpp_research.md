# Research: sources/llvm-project/mlir/lib/Dialect/IRDL/IRDLVerifiers.cpp

## Purpose
Implements verifier objects used to validate attributes, types, operation operands/results, and regions for dynamically loaded IRDL definitions.

## Important APIs/data structures
Core classes are `ConstraintVerifier`, `IsConstraint`, `BaseAttrConstraint`, `BaseTypeConstraint`, `DynParametricAttrConstraint`, `DynParametricTypeConstraint`, `AnyOfConstraint`, `AllOfConstraint`, `AnyAttributeConstraint`, and `RegionConstraint`.

## Control Flow
`ConstraintVerifier` memoizes assigned constraint variables and enforces equality on repeated use. Specific constraints check exact attributes, base type IDs, dynamic type/attribute definitions, parameter constraints, any/all composition, or unconstrained attributes. `RegionConstraint` validates block count and entry block argument type constraints.

## Dependencies
Depends on MLIR attributes, builtin attributes, diagnostics, extensible dialects, locations, regions, values, and IRDL verifier declarations.

## Integration Points
Verifier objects are built by `IRDLOps.cpp` and invoked by `IRDLLoading.cpp` dynamic operation/type/attribute verifiers.

## Risks
Constraint assignment is stateful per verification; callers must create a fresh `ConstraintVerifier` for each operation/type/attribute verification. Diagnostic text for parametric constraints must remain clear because these errors surface to IRDL users.

## Test/build signals
Tests should cover repeated constraint variable equality, exact and base constraints, dynamic parametric parameter checking, any/all composition, unconstrained attributes, and region argument/block-count diagnostics.
