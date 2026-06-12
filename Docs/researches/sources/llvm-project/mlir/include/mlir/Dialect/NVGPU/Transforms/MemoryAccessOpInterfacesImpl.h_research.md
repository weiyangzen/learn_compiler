# Research: sources/llvm-project/mlir/include/mlir/Dialect/NVGPU/Transforms/MemoryAccessOpInterfacesImpl.h

## Purpose
Declares registration for NVGPU external models of MemRef memory access operation interfaces.

## Important APIs/data structures
The public API is `mlir::nvgpu::registerMemoryAccessOpInterfacesExternalModels(DialectRegistry &registry)`.

## Control flow
There is no local algorithm. Registration attaches external models to NVGPU operations so generic memory access transformations can query and update them.

## Dependencies
Only `DialectRegistry` is forward-declared. The registered models depend conceptually on MemRef's memory access interfaces.

## Integration points
This connects NVGPU ops such as `nvgpu.ldmatrix` and `nvgpu.device_async_copy` to generic MemRef alias folding and reindexing transformations.

## Risks
Incorrect external models can rewrite GPU memory operations unsafely, especially where vector fragments, copy sizes, or implicit offsets matter. Missing registration prevents generic transforms from seeing NVGPU memory accesses.

## Test/build signals
Compilation and symbol linkage are build signals. Behavioral tests should fold or reindex MemRef aliases through representative NVGPU memory ops after registration.
