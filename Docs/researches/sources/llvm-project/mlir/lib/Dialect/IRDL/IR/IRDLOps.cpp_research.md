# Research: sources/llvm-project/mlir/lib/Dialect/IRDL/IR/IRDLOps.cpp

## Purpose
Builds runtime verifier objects from individual IRDL constraint operations.

## Important APIs/data structures
Implements `getVerifier` methods for `IsOp`, `BaseOp`, `ParametricOp`, `AnyOfOp`, `AllOfOp`, `AnyOp`, and `RegionOp`. It constructs `Constraint` subclasses such as `IsConstraint`, `BaseTypeConstraint`, `BaseAttrConstraint`, `DynParametricTypeConstraint`, `DynParametricAttrConstraint`, `AnyOfConstraint`, `AllOfConstraint`, `AnyAttributeConstraint`, and `RegionConstraint`.

## Control Flow
Constraint operands are mapped to indices in the shared constraint slot list. `BaseOp` resolves either dynamic IRDL type/attribute symbols or registered abstract type/attribute names. `ParametricOp` resolves a referenced dynamic type/attribute and stores parameter constraint indices. Composite ops store the indices of their child constraints.

## Dependencies
Depends on IRDL definitions, IRDL symbol lookup, MLIR value ranges, dynamic type/attribute definitions, and abstract type/attribute lookup.

## Integration Points
Called by `IRDLLoading.cpp` when creating verifiers for dynamic operations, types, and attributes. The returned constraint objects are later evaluated by `ConstraintVerifier`.

## Risks
The code assumes prior verifier checks guarantee symbol references point to type or attribute definitions. Missing registered abstract types/attributes emit errors and return null verifier objects.

## Test/build signals
Tests should cover registered base constraints, symbol-ref base constraints, parametric dynamic constraints, composite any/all constraints, unconstrained any, and region argument constraints.
