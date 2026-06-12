# Research: sources/llvm-project/mlir/include/mlir/Dialect/IRDL/IRDLVerifiers.h

## Purpose

`IRDLVerifiers.h` declares the runtime verifier model generated from IRDL definitions. It converts IRDL constraints into C++ constraint objects that can verify dynamic attributes, types, operation operands/results, attributes, and regions.

## Important APIs and Data Structures

- `ConstraintVerifier` owns per-verification variable assignment state.
- `Constraint` is the abstract base for attribute-level checks.
- Concrete constraints include `IsConstraint`, `BaseAttrConstraint`, `BaseTypeConstraint`, `DynParametricAttrConstraint`, `DynParametricTypeConstraint`, `AnyOfConstraint`, `AllOfConstraint`, and `AnyAttributeConstraint`.
- `RegionConstraint` checks region argument and block-count requirements.
- `createVerifier(OperationOp, typeDefs, attrDefs)` returns an operation verifier function.

## Control Flow

Verification starts with a vector of constraint objects. `ConstraintVerifier::verify` checks a variable slot against an attribute: if the slot is already assigned, the attribute must match; otherwise the slot is assigned and its constraint is evaluated. Parametric constraints recursively verify parameters, unions try alternatives, intersections require all children, and region constraints verify block counts and entry block argument constraints through the same context.

## Dependencies

The header uses MLIR attributes, regions, diagnostics, LLVM containers, `DynamicTypeDefinition`, and `DynamicAttrDefinition`. It depends on IRDL op declarations such as `TypeOp`, `AttributeOp`, and `OperationOp` by forward declaration.

## Integration Points

`IRDLLoading.h` can use `createVerifier` when registering dynamic operations. Constraint classes correspond directly to constraint operations declared in `IRDLOps.td`. Dynamic type and attribute definitions map symbolic IRDL declarations to runtime parameter checks.

## Risks

Variable assignment is stateful and must handle null attributes for optional parameters. Type constraints are represented as `TypeAttr` attributes, so missing wrapping checks can blur type and attribute verification. Any-of verification must avoid leaking failed branch assignments into later branches.

## Test and Build Signals

Build signals include successful linkage with IRDL verifier implementations. Test signals include equality constraints sharing variables, parametric dynamic type/attribute verification, any-of/all-of behavior, null optional parameters, region argument and block-count validation, and diagnostics that point to rejected dynamic operations.
