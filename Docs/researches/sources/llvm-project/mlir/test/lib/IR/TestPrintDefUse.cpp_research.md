# Research: sources/llvm-project/mlir/test/lib/IR/TestPrintDefUse.cpp

## Purpose
This file defines a generic pass that prints operation operands, defining producers, result counts, and users to illustrate MLIR def-use chains.

## Important APIs/Data Structures
- `TestPrintDefUsePass` is an `OperationPass<>` registered as `test-print-defuse`.
- It uses `Operation::walk`, `Value::getDefiningOp`, `BlockArgument`, `OpResult`, `use_empty`, `hasOneUse`, `getNumUses`, and `getUsers`.

## Control Flow
The pass recursively walks from the current operation. For each operation, it prints operand count and producer information, then prints every result and the operations that use it.

## Dependencies
The file depends on builtin ops and pass infrastructure.

## Integration Points
`registerTestPrintDefUsePass()` exposes the pass for lit tests and examples that need deterministic def-use inspection.

## Risks
User order follows MLIR use-list order, which can be affected by transformations or bytecode use-list preservation. The pass prints every nested operation, so output can be large.

## Test/Build Signals
Expected signals are structured `Visiting op`, operand producer, and result user lines for each operation in the walked IR.
