# Research: sources/llvm-project/mlir/include/mlir/Dialect/PDL/IR/PDLOps.td

## Purpose
Defines the Pattern Descriptor Language operations used to represent rewrite patterns, structural matches, native constraints, and rewrites as MLIR.

## Important APIs/Data Structures
Core ops include `ApplyNativeConstraintOp`, `ApplyNativeRewriteOp`, `AttributeOp`, `OperandOp`, `OperandsOp`, `OperationOp`, `PatternOp`, `RangeOp`, `ReplaceOp`, `ResultOp`, `ResultsOp`, `RewriteOp`, `TypeOp`, and `TypesOp`. These use PDL handle types, symbol traits, side-effect traits, custom assembly hooks, generated builders, and verifier or region-verifier hooks.

## Control Flow
`pdl.pattern` contains matcher operations and terminates with `pdl.rewrite`. `pdl.rewrite` either names an external rewrite or contains inline rewrite IR. Matching is represented structurally through operation, operand, result, type, and attribute handles; rewrite control is expressed through erase, replace, range construction, and native rewrite calls.

## Dependencies
Includes PDL types, op assembly interfaces, symbol interfaces, and side-effect interfaces.

## Integration Points
This ODS is consumed by the PDL dialect build to generate C++ classes and docs. It feeds PDL-to-PDLInterp lowering and any frontend or tool that emits declarative rewrite patterns.

## Risks
Verifier rules are central: attributes cannot be over-constrained, rewrite-created operation result types must be inferable, result group typing must match ODS expectations, and `RewriteOp` region/external forms must remain mutually consistent. Custom assembly formats are user-facing syntax contracts.

## Test/Build Signals
Signals include TableGen generation, compile success of generated ops, parser/printer round trips for every op form, verifier diagnostic tests, and lowering tests that translate PDL patterns to interpreter operations.
