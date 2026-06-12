# Research: sources/llvm-project/mlir/test/python/dialects/transform_gpu_ext.py

## Purpose

`transform_gpu_ext.py` validates GPU transform extension builders for mapping forall loops to GPU blocks and threads.

## Important APIs/Data Structures

It uses `gpu.MapForallToBlocksOp`, `gpu.MapNestedForallToThreadsOp`, transform sequence types, block/thread mapping attributes, and optional grid dimension attributes.

## Control Flow

The common runner creates a transform sequence target; individual tests emit compact, typed, and attribute-rich versions of block and thread mapping operations.

## Dependencies

Dependencies are `mlir.ir`, `mlir.dialects.transform`, and `mlir.dialects.transform.gpu`.

## Integration Points

The file checks Python construction of transform scripts that later guide GPU mapping/lowering of structured loops.

## Risks

Mapping ops encode hardware dimensions in attributes; default values and enum/list handling are easy to regress. The test does not apply mappings to payload IR.

## Test/Build Signals

FileCheck validates operation spelling, result types, and mapping attributes under `%PYTHON` execution.
