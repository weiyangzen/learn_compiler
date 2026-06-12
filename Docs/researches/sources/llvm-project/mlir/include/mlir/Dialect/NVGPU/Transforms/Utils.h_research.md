# Research: sources/llvm-project/mlir/include/mlir/Dialect/NVGPU/Transforms/Utils.h

## Purpose
Declares small NVGPU transform utility accessors for generic load/store-like operations.

## Important APIs/data structures
APIs include `getIndices(Operation *)`, `setIndices(Operation *, ArrayRef<Value>)`, `getValueStored(Operation *)`, and `getMemrefOperand(Operation *)`.

## Control flow
No implementation is provided here. The functions inspect or update operation operands according to the operation kind handled by the implementation.

## Dependencies
Includes `mlir/IR/Operation.h` and uses `Operation::operand_range`, `ArrayRef<Value>`, and `Value`.

## Integration points
Used by shared-memory optimization and related transformations that need to treat different memory ops uniformly when reading or changing indices.

## Risks
Utility functions must correctly distinguish loads, stores, and NVGPU memory ops. Misidentifying operand positions can corrupt IR or rewrite the stored value instead of indices.

## Test/build signals
Compilation validates declarations. Behavioral tests should exercise supported load/store operation kinds and verify index mutation affects the expected operands.
