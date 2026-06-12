# Research: sources/llvm-project/mlir/unittests/IR/ValueTest.cpp

## Purpose
`ValueTest.cpp` verifies MLIR value use-count helper APIs on operation results produced by test dialect operations.

## Important APIs and Data Structures
`Value::getNumUses`, `hasNUses`, `hasNUsesOrMore`, `OpBuilder`, `ModuleOp`, `test::ThreeResultOp`, `test::OneOperandOp`, and builtin integer types.

## Control Flow
Each test creates a module and an operation with three results. It first checks zero-use state, then inserts one or more consumer operations using selected results and asserts exact-use and at-least-use predicates for affected and unaffected values.

## Dependencies
Depends on MLIR value/use infrastructure, builders, operation support, builtin types, and the MLIR test dialect ops.

## Integration Points
Use-count queries are common in canonicalization, DCE, folding, and rewrite legality checks. These tests ensure result values track def-use edges as consumers are created.

## Risks
Use-list updates must be precise per result, not per operation. Off-by-one or shared-list regressions can make transforms erase live values or miss simplification opportunities.

## Test and Build Signals
`ValueTest.getNumUses`, `ValueTest.hasNUses`, and `ValueTest.hasNUsesOrMore` passing validate the core use-list query behavior.
