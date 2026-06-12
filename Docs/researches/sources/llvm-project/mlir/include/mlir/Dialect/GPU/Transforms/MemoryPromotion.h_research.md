# Research: sources/llvm-project/mlir/include/mlir/Dialect/GPU/Transforms/MemoryPromotion.h

## Purpose
Declares a utility for promoting GPU function arguments into workgroup memory and inserting the necessary copies.

## Important APIs/data structures
The exposed API is `promoteToWorkgroupMemory(gpu::GPUFuncOp op, unsigned arg)`, operating on a GPU function and the index of the argument to promote.

## Control flow
The implementation is expected to allocate or add workgroup memory attribution for the selected argument and insert copies at the beginning and end of the function to move data between memory hierarchy levels.

## Dependencies
Forward declares `gpu::GPUFuncOp`; this header does not pull in full GPU op definitions.

## Integration points
Used by GPU memory hierarchy optimization passes that want to stage data in workgroup memory. It relies on `gpu.func` support for workgroup attributions declared in `GPUOps.td`.

## Risks
Promotion must preserve aliasing, memory effects, and synchronization requirements. Incorrect copy placement around barriers or returns can change program behavior. Argument indices must refer to function inputs, not attribution block arguments.

## Test/build signals
Build should link against the implementation. Transformation tests should check workgroup attribution creation, inserted prologue/epilogue copies, and correctness for functions with existing workgroup/private attributions.
