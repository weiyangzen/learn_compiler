# Research: sources/llvm-project/mlir/include/mlir/Dialect/MemRef/IR/MemRefOps.td

## Purpose
Defines the TableGen operation surface for the MLIR MemRef dialect. It covers allocation, deallocation, views, metadata extraction, memory access, DMA, globals, atomics, shape reshaping, casts, and optimization assumptions over memref values.

## Important APIs/data structures
Key TableGen classes are `MemRef_Op`, `MemRef_OpWithOffsetSizesAndStrides`, and `AllocLikeOp`. Important ops include `memref.alloc`, `memref.alloca`, `memref.realloc`, `memref.load`, `memref.store`, `memref.subview`, `memref.copy`, `memref.cast`, `memref.memory_space_cast`, `memref.extract_strided_metadata`, `memref.expand_shape`, `memref.collapse_shape`, `memref.global`, `memref.get_global`, and atomic/DMA operations.

## Control flow
The file is declarative. Control behavior is expressed through regions on operations such as `alloca_scope`, `generic_atomic_rmw`, and `atomic_yield`, plus traits and interfaces that later generated C++ uses for parsing, verification, folding, canonicalization, and side-effect modeling.

## Dependencies
It includes MemRef base definitions, MemRef memory access interfaces, Arith base definitions, cast/control-flow/type-inference/memory-slot/shaped/side-effect/view-like interfaces, symbol interfaces, and op assembly interfaces.

## Integration points
Generated declarations and definitions feed the MemRef dialect C++ implementation. Interfaces connect these ops to bufferization, alias folding, view-like rewrites, type inference, memory-space casts, range construction, canonicalizers, and lowering pipelines.

## Risks
Many ops carry dynamic/static shape, offset, stride, and memory-space contracts. Incorrect verifier or builder assumptions can make aliasing, rank-reduction, layout-map normalization, or inbounds reasoning unsound. Assumption ops such as `assume_alignment` and `distinct_objects` intentionally create undefined or poison behavior when the promise is false.

## Test/build signals
The build should regenerate MemRef op includes from this TableGen file. Relevant signals are TableGen generation success, dialect parser/printer tests, op verifier tests, canonicalization tests, alias/view folding tests, and conversion tests that rely on MemRef op interfaces.
