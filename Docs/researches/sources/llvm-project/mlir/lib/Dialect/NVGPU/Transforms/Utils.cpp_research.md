# Research: sources/llvm-project/mlir/lib/Dialect/NVGPU/Transforms/Utils.cpp

## Purpose
This file provides small operation-shape utilities used by NVGPU transforms. It hides differences between memref, vector, transfer, ldmatrix, and async-copy operations when transforms need indices, stored values, or base memrefs.

## Important APIs/data structures
- `nvgpu::getIndices(Operation *)` returns the relevant index operand range for supported load/store/copy operations.
- `nvgpu::setIndices(Operation *, ArrayRef<Value>)` mutates the relevant index operands.
- `nvgpu::getValueStored(Operation *)` returns the stored vector/scalar value from supported store operations.
- `nvgpu::getMemrefOperand(Operation *)` returns the base memref from supported load/store/transfer operations.

## Control Flow
Each utility dispatches by `dyn_cast` over a fixed list of operation classes and returns or mutates the corresponding operand segment. Unsupported operation kinds reach `llvm_unreachable`, so callers are expected to pre-filter operation types.

## Dependencies
The file depends on memref, vector, and NVGPU dialect operation definitions. It implements declarations from `mlir/Dialect/NVGPU/Transforms/Utils.h`.

## Integration Points
`CreateAsyncGroups.cpp` uses these helpers to recognize and rewrite vector copy patterns across transfer and vector load/store variants. `OptimizeSharedMemory.cpp` uses them to rewrite indices for `memref`, `vector`, `nvgpu.ldmatrix`, and `nvgpu.device_async_copy` operations without duplicating dispatch logic.

## Risks
The helpers are intentionally not defensive; passing an unsupported operation is undefined at runtime through `llvm_unreachable`. For `DeviceAsyncCopyOp`, `getIndices` and `setIndices` refer to destination indices only, which is appropriate for shared-memory destination optimization but not for generic source-index manipulation.

## Test/build signals
Tests should indirectly cover these helpers through async-group creation and shared-memory optimization. Any addition of a supported operation in callers should be paired with a utility update, otherwise new paths may compile but crash when reached.
