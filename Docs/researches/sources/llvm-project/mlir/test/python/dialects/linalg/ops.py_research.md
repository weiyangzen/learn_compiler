# Research: sources/llvm-project/mlir/test/python/dialects/linalg/ops.py

## Purpose
This is a broad smoke and API test for linalg Python bindings. It exercises named op wrappers, generic-region decorators, tensor and memref variants, custom indexing maps, pack/unpack, elementwise ops, reduce/map decorators, and builtin-region filling.

## Important APIs/data structures
Key APIs include `linalg.fill`, `linalg.TransposeOp`, `linalg.BroadcastOp`, `linalg.generic`, `linalg.MatmulOp`, `linalg.matmul`, `linalg.ContractOp`, `linalg.contract`, `linalg.BatchMatmulOp`, `linalg.BatchReduceMatmulOp`, `linalg.pack`, `linalg.unpack`, `linalg.ElementwiseOp`, `linalg.reduce`, `linalg.map`, and `linalg.fill_builtin_region`. It also uses `AffineMap`, `IteratorType`, `ElementwiseKind`, `RankedTensorType`, and `MemRefType`.

## Control flow
The `run` decorator executes each test immediately. Individual tests build modules in fresh contexts, define `func.FuncOp.from_py_func` functions, insert linalg operations, fill regions where needed, verify some modules, and print IR for FileCheck.

## Dependencies
The file depends on arith, func, linalg, tensor, memref, builtin dialects, linalg OpDSL language imports, `mlir.extras.types`, and core `mlir.ir`.

## Integration points
It validates both generated OpView constructors and ergonomic Python wrapper functions. It checks interaction with tensor result production, memref side-effecting forms, affine-map attributes, region body generation, and Python decorator-based region construction.

## Risks
The file has wide blast radius. Changes to wrapper return types, inferred result tensors, region filling, affine map inference, or operation assembly format can break many checks. Tensor versus memref behavior must remain distinct.

## Test/build signals
The lit command is `%PYTHON %s | FileCheck %s`. Passing output contains expected linalg IR for fill, transpose, broadcast, generic, matmul/contract variants, batch variants, pack/unpack, elementwise, reduce, and map tests.
