# Research: sources/llvm-project/mlir/test/lib/IR/TestPrintInvalid.cpp

## Purpose
This file tests printing of invalid and then valid operations by constructing a `func.func` without a terminator, printing it, adding a return, and printing again.

## Important APIs/Data Structures
- `TestPrintInvalidPass` is an `OperationPass<ModuleOp>` registered as `test-print-invalid`.
- It declares a dependency on `func::FuncDialect`.
- It uses `func::FuncOp::create`, `addEntryBlock`, `func::ReturnOp::create`, and operation printing.

## Control Flow
The pass creates a temporary function in the module body region, prints it while invalid due to a missing return, inserts a return into its entry block, prints the now-valid function, and erases it.

## Dependencies
The file depends on Func dialect ops, builtin ops, pass infrastructure, and raw streams.

## Integration Points
`registerTestPrintInvalidPass()` provides a focused pass for tests of MLIR printer behavior with invalid IR.

## Risks
The pass intentionally creates invalid IR transiently. Any verification inserted between creation and repair would fail.

## Test/Build Signals
Expected output has `Invalid operation:` followed by the unterminated function and `Valid operation:` after adding `func.return`.
