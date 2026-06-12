# Research: sources/llvm-project/mlir/test/python/dialects/shard.py

## Purpose

`shard.py` smoke-tests Python builders for the shard dialect, focusing on grid declaration and collective communication operations.

## Important APIs/Data Structures

Important APIs are `shard.GridOp`, `shard.AllReduceOp`, `shard.AllGatherOp`, `shard.ProcessLinearIndexOp`, `shard.ShardOp`, `func.FuncOp.from_py_func`, ranked tensor types, and MLIR module/context/location helpers.

## Control Flow

The module helper creates an isolated module for each test. `testShardGrid` emits a grid object. `testCollectiveOperations` builds function-level collective operations over tensor values, then prints the module for FileCheck matching.

## Dependencies

The file imports `mlir.ir`, `mlir.dialects.shard`, and `mlir.dialects.func`.

## Integration Points

It verifies that shard dialect opviews participate in standard Python IR construction and function insertion, which is the surface used by distributed tensor lowering tests.

## Risks

Collective operations have attribute-heavy signatures; Python builder regressions may silently misorder dimensions, grid symbols, or result types. The test is also tied to the dialect's printed assembly format.

## Test/Build Signals

`# RUN: %PYTHON %s | FileCheck %s` plus `CHECK-LABEL` sections for grid and collective operations are the acceptance signals.
