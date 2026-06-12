# Research: sources/llvm-project/mlir/include/mlir/ExecutionEngine/MemRefUtils.h

## Purpose

`MemRefUtils.h` provides C++ helpers for allocating and owning dense buffers that conform to MLIR's strided memref ABI.

## Important APIs and Data Structures

Internal helpers include `makeStrides`, `makeStridedMemRefDescriptor` for ranked and rank-zero descriptors, and `allocAligned`. Public APIs include `AllocFunType`, `ElementWiseVisitor<T>`, and `OwningMemRef<T, Rank>`, which owns a `StridedMemRefType<T, Rank>` plus a custom deleter.

## Control Flow

`OwningMemRef` validates shape and allocation shape, computes element count, allocates aligned storage, builds a descriptor, and either initializes every element through a visitor or zeroes memory. Destruction invokes the configured deleter on the descriptor.

## Dependencies

It depends on `CRunnerUtils.h` for descriptor types, MLIR support aliases, LLVM `ArrayRef` and utility headers, standard allocation and optional/function utilities, and raw ostream support.

## Integration Points

External test harnesses and framework integrations use this class to prepare memref arguments for `ExecutionEngine::invoke` or direct C interface calls.

## Risks

Alignment must be a power of two and at least element size. `shapeAlloc` must dominate logical shape. Move assignment is declared with `const &&`, which is unusual for move semantics and should be treated carefully. Custom deleters must free the original `basePtr`, not the aligned data pointer.

## Test/Build Signals

Signals include allocation tests for ranks zero and higher, shape padding/stride tests, visitor initialization tests, alignment tests, move/destruction ownership tests, and JIT invocation tests using `OwningMemRef` descriptors.
