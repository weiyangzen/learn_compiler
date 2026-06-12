# Research: sources/llvm-project/mlir/lib/Dialect/SparseTensor/Transforms/Utils/CodegenUtils.cpp

## Purpose
This file implements shared MLIR code-generation helpers for sparse tensor lowering. It covers runtime type encodings, scalar/memref/tensor helper generation, sparse constants, reshape coordinate math, buffer allocation, sparse reader setup, and dimension-level map buffer construction.

## Important APIs/data structures
Implemented APIs include overhead and primary type encoding/suffix functions, `isValidPrimaryType`, `genCast`, `genScalarToTensor`, `genIndexLoad`, `getOneAttr`, `genIsNonzero`, `genReshapeDstShape`, `reshapeCvs`, `getFunc`, `createFuncCall`, `getOpaquePointerType`, `genAlloca`, `genAllocaScalar`, `allocaBuffer`, `allocDenseTensor`, `deallocDenseTensor`, `sizesFromSrc`, `getTop`, `foreachInSparseConstant`, `loadAll`, `storeAll`, `genToMemref`, slice offset/stride folding, `genReader`, and `genMapBuffers`.

Data values produced include type-encoding constants, memref buffers for temporary arrays, dense tensor buffers, sparse tensor reader handles, dimension-size buffers, level-size buffers, and encoded dim-to-level/level-to-dim mapping buffers.

## Control Flow
Runtime encoding helpers map MLIR types and sparse encoding bitwidths to SparseTensor runtime enum values and function-name suffixes. Casting helpers choose index casts or scalar dtype conversion. Buffer helpers emit alloca/alloc, stores, loads, and zero fills. Sparse constants are converted to sorted COO-like attribute pairs, remapped through a level order, and passed to a callback as constant coordinate/value MLIR operations.

`genReader` builds a static-shape buffer, creates a checked sparse tensor reader runtime call, and replaces dynamic dimension sizes with values read back from the reader. `genMapBuffers` reuses buffers for identity maps and otherwise encodes supported affine map forms into compact integer descriptors while computing level sizes.

## Dependencies
The file depends on `CodegenUtils.h`, bufferization IR, linalg IR/utilities, memref IR, tensor IR, MLIR type/value infrastructure, and sparse tensor type/encoding utilities. Runtime-related helpers assume named C interface functions such as `createCheckedSparseTensorReader` and `getSparseTensorReaderDimSizes`.

## Integration Points
These helpers are used across SparseTensor transform implementations: sparsification, sparse conversion/codegen, descriptor handling, loop emitters, and reshape/constant handling. `getFunc` and `createFuncCall` are the common path for declaring and calling runtime support functions in the surrounding module.

## Risks
Unsupported type encodings call `llvm_unreachable`, so callers must validate element and overhead types before encoding. `genMapBuffers` supports only expected affine map shapes for sparse tensor encodings and reports fatal errors otherwise. Runtime function names and ABI attributes must match the execution engine support library. Debug assertions in `loadAll`/`storeAll` validate memref rank/size only in assertion builds.

## Test/build signals
Build signals include linking against dialects for arith, complex, bufferization, linalg, memref, tensor, func, and LLVM. Tests should cover type encoding suffixes, primary type validation, index load widening, reshape size/coordinate math, sparse constants sorting, dynamic-shape reader setup, slice offset/stride folding, and non-identity dim/level map buffer generation.
