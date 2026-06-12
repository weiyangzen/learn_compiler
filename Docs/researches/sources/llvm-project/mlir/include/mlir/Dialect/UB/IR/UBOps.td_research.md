# Research: sources/llvm-project/mlir/include/mlir/Dialect/UB/IR/UBOps.td

## Purpose
Declares the UB dialect, poison attribute, and UB operations for deferred and immediate undefined behavior.

## Important APIs/data structures
Defines `UB_Dialect` named `ub` with C++ namespace `mlir::ub`, constant materializer support, and default attribute printer/parser. Defines `PoisonAttr` implementing `PoisonAttrInterface`, `ub.poison` as a `ConstantLike` and `Pure` op with any result type, and `ub.unreachable` as a terminator.

## Control flow
`ub.poison` materializes a compile-time poison value, optionally carrying a poison attribute for additional semantics such as partial poison. `ub.unreachable` marks immediate undefined behavior if execution reaches it.

## Dependencies
Includes side-effect interfaces, attribute/type base definitions, and UB attr interfaces.

## Integration points
The poison op participates in constant materialization and folding/matching through UB matchers. `ub.unreachable` integrates into region terminator positions where immediate undefined behavior is modeled.

## Risks
The default poison attribute is an interface value with empty builder syntax, so generated default-valued attr behavior must remain consistent. `ub.unreachable` as a terminator must only appear where region structure permits terminators.

## Test/build signals
Parser/printer tests should cover short/long `ub.poison`, poison attrs, folding, constant materialization, and `ub.unreachable` placement/verification.
