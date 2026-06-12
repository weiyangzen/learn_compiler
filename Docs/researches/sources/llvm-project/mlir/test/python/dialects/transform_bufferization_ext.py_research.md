# Research: sources/llvm-project/mlir/test/python/dialects/transform_bufferization_ext.py

## Purpose

`transform_bufferization_ext.py` tests transform dialect extension builders for bufferization operations.

## Important APIs/Data Structures

It exercises `bufferization.EmptyTensorToAllocTensorOp`, `bufferization.OneShotBufferizeOp`, `transform.SequenceOp`, `transform.AnyOpType`, `transform.OperationType`, `transform.YieldOp`, and `LayoutMapOption` attributes.

## Control Flow

The shared `run` helper creates a transform sequence and passes its target handle to each test. Tests build compact and typed forms, then add attribute-heavy one-shot bufferization variants.

## Dependencies

Dependencies are `mlir.ir`, `mlir.dialects.transform`, `mlir.dialects.transform.bufferization`, and `mlir.dialects.bufferization.LayoutMapOption`.

## Integration Points

The file verifies that bufferization transform extension ops are exposed in Python and compose with transform sequence regions.

## Risks

One-shot bufferization has many optional flags; builder argument ordering and enum conversion are likely regression points. This test validates construction but not actual bufferization behavior.

## Test/Build Signals

FileCheck matches emitted transform bufferization ops in compact, typed, and attributed forms.
