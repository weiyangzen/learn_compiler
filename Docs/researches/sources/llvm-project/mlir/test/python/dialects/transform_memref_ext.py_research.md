# Research: sources/llvm-project/mlir/test/python/dialects/transform_memref_ext.py

## Purpose

`transform_memref_ext.py` validates memref transform extension builders for allocation conversion and multi-buffering.

## Important APIs/Data Structures

Important APIs include `memref.MemRefAllocaToAllocOp`, `memref.MemRefMultiBufferOp`, transform sequence builders, operation handle types, and multi-buffer attributes such as factor and skip-analysis.

## Control Flow

Each test is executed inside a sequence with a target handle. Compact and typed builders are tested first, followed by an attribute-heavy multi-buffer operation.

## Dependencies

Dependencies are `mlir.ir`, `mlir.dialects.transform`, and `mlir.dialects.transform.memref`.

## Integration Points

The file checks the Python transform extension surface used to describe memref rewrites in transform scripts.

## Risks

Builder overloads must distinguish target handles from result type arguments and optional attributes. Execution semantics are outside this test.

## Test/Build Signals

The FileCheck run validates printed `transform.memref.*` operation forms.
