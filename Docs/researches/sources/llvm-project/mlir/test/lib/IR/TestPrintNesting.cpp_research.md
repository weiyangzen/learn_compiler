# Research: sources/llvm-project/mlir/test/lib/IR/TestPrintNesting.cpp

## Purpose
This file prints the nested structure of MLIR operations, regions, and blocks to illustrate IR containment.

## Important APIs/Data Structures
- `TestPrintNestingPass` is an `OperationPass<>` registered as `test-print-nesting`.
- It recursively uses `Operation`, `Region`, and `Block` APIs.
- `IdentRAII` manages indentation depth for printed output.

## Control Flow
The pass starts at the current operation, prints operation name, operands, results, and attributes, then recurses through each region and block until all nested operations are printed.

## Dependencies
The file depends on builtin ops and pass infrastructure.

## Integration Points
`registerTestPrintNestingPass()` exposes this structural printer to lit tests and educational IR examples.

## Risks
Block operation count uses linked-list `size()`, which is noted as O(n). Very large IR can produce large output and extra traversal cost.

## Test/Build Signals
Expected signals are indented `visiting op`, `Region with`, and `Block with` lines that mirror IR nesting.
