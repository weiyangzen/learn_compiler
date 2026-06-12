# Research: sources/llvm-project/mlir/lib/Dialect/PDL/IR/PDL.cpp

## Purpose

This file implements the Pattern Descriptor Language dialect operation behavior. It registers PDL operations and types, verifies matcher and rewrite invariants, supplies custom parsing/printing for selected operations, and enforces structural rules for `pdl.pattern`.

## Important APIs and data structures

- `PDLDialect::initialize()` registers generated PDL operations and calls `registerTypes()`.
- `hasBindingUse()` and `verifyHasBindingUse()` enforce that matcher-body values such as operands, operations, attributes, and types are bound or used by bindable operations.
- `visit()` traverses connected matcher components through `pdl.operation`, operand/result ops, parent relationships, and users.
- Operation verifiers include `ApplyNativeConstraintOp::verify`, `ApplyNativeRewriteOp::verify`, `AttributeOp::verify`, `OperationOp::verify`, `PatternOp::verifyRegions`, `RangeOp::verify`, `ReplaceOp::verify`, `ResultsOp::verify`, `RewriteOp::verifyRegions`, `TypeOp::verify`, and `TypesOp::verify`.
- `parseOperationOpAttributes` and `printOperationOpAttributes` handle the `{ "attr" = %value }` attribute operand syntax of `pdl.operation`.
- `verifyResultTypesAreInferrable()` validates result type constraints for operations created inside inline rewrites.

## Control flow

Dialect initialization loads generated operations and type definitions. During verification, simple ops first enforce local operand/result constraints, such as native constraints needing arguments or replacement operations being mutually exclusive with replacement values.

`OperationOp::verify()` checks rewrite context requirements, attribute name/value count consistency, type inference availability, and bindable use requirements. If an operation is created inside `pdl.rewrite` and might not infer result types, `verifyResultTypesAreInferrable()` checks replacement uses, constant type ops, native rewrite results, or matcher-constrained type values.

`PatternOp::verifyRegions()` checks that the pattern terminates with `pdl.rewrite`, contains only PDL ops, has at least one `pdl.operation`, and that rewrite-used matcher operations form one connected component. `RewriteOp::verifyRegions()` distinguishes external rewrites from inline rewrite regions and validates region/argument shape accordingly.

## Dependencies

The implementation depends on generated PDL op declarations, PDL type definitions, MLIR built-in types, `InferTypeOpInterface`, and LLVM `TypeSwitch`. It uses MLIR operation users, block/region traversal, registered operation names, and diagnostic notes.

## Integration points

PDL patterns consumed by pattern compilation or interpretation rely on these verifiers to reject ambiguous, disconnected, or unbound matcher structures. PDLInterp depends on the dialect and types registered here. Rewriter infrastructure relies on the result-type inferrability checks to ensure inline rewrites have enough information to create valid operations.

## Risks

- Connected-component verification only considers matcher values with users in `pdl.rewrite`, while unbound values are caught by separate checks; changes to rewrite user patterns must preserve that split.
- Type inferrability checks use registered operation traits/interfaces when concrete op names are known. Unknown or dynamically registered operations can reduce verification precision.
- Binding checks recurse through `pdl.result` and `pdl.results`; new binding-like ops need updates or generated traits to avoid false diagnostics.
- Inline/external rewrite region rules are strict and can reject partially constructed IR during transformations unless construction order accounts for verification timing.

## Test/build signals

Tests should cover PDL patterns with missing rewrites, non-PDL operations in pattern bodies, disconnected matcher components, unbound operands/results/types/attributes, invalid native constraints/rewrites, operation attribute name/value mismatches, inline rewrite result type inference failures, range element mismatches, and replacement operand exclusivity. Build coverage comes from `MLIRPDLDialect`.
