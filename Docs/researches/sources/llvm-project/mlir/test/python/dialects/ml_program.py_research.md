# Research: sources/llvm-project/mlir/test/python/dialects/ml_program.py

## Purpose
This smoke test checks Python builders for the ML Program dialect, including function construction, return operations, globals, and global stores through nested symbol references.

## Important APIs/data structures
The file uses `ml_program.FuncOp`, `ml_program.ReturnOp`, `ml_program.GlobalOp`, `ml_program.GlobalStoreOp`, `builtin.ModuleOp`, `FunctionType`, `IntegerType.get_signed`, `StringAttr`, and `arith.ConstantOp`.

## Control flow
Each decorated test creates a fresh module. `testFuncOp` builds an `ml_program.func`, adds an entry block, and returns its argument. `testGlobalStoreOp` emits a constant, creates a nested builtin module with a public mutable global, and emits `ml_program.global_store` to `@symbol1::@symbol2`.

## Dependencies
Dependencies are MLIR IR, ml_program, arith, and builtin dialect Python bindings.

## Integration points
The test verifies that ML Program ops interact with builtin module symbols and standard IR attribute setting. It also checks the Python builder path for symbol-list global references.

## Risks
Nested symbol reference syntax and function type construction are exact. Global visibility/mutability printing changes would affect checks.

## Test/build signals
The lit command is `%PYTHON %s | FileCheck %s`. Passing output includes `ml_program.func @foobar`, `ml_program.return`, a nested `module @symbol1`, `ml_program.global public mutable @symbol2`, and `ml_program.global_store @symbol1::@symbol2`.
