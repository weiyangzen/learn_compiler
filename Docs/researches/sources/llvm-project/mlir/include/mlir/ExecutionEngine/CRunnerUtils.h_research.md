# Research: sources/llvm-project/mlir/include/mlir/ExecutionEngine/CRunnerUtils.h

## Purpose

`CRunnerUtils.h` declares runtime data structures and C ABI helpers for MLIR-generated code, especially vectors, ranked/unranked memrefs, printing, timing, randomization, shuffle, and sorting.

## Important APIs and Data Structures

Important templates include padded `Vector`, `Vector1D`-`Vector4D`, `StridedMemRefType<T,N>`, `StridedMemrefIterator`, `UnrankedMemRefType<T>`, `DynamicMemRefType<T>`, and `DynamicMemRefIterator`. Exported C functions include `memrefCopy`, scalar/vector print helpers, `printFlops`, `rtclock`, random generator functions, `_mlir_ciface_shuffle`, and typed `_mlir_ciface_stdSort*` helpers.

## Control Flow

Generated MLIR code passes descriptors using the struct layouts declared here. Iterators walk strided memory by maintaining indices and offsets. Dynamic memrefs reinterpret an unranked descriptor into base/data/offset/sizes/strides metadata. Runtime calls operate on the C ABI descriptors.

## Dependencies

It depends on standard arrays, assertions, integer types, initializer lists, vectors, and platform export attributes. It is designed to remain C++11-compatible and retargetable to environments without a full C++ runtime where possible.

## Integration Points

This file is included by runner utilities, memref allocation helpers, and external C++ harnesses invoking MLIR-generated functions. Lowerings for `memref.copy`, `vector.print`, timing, randomization, and sorting emit symbols declared here.

## Risks

Descriptor layout is ABI-sensitive. Padding for 1D vectors must match LLVM vector layout. Unranked descriptor reinterpretation assumes sizes and strides are stored contiguously after the rank-1 descriptor prefix. Iterator offset handling must support rank-zero and non-contiguous strides.

## Test/Build Signals

Signals include runtime library compilation, ABI tests invoking JITed memref functions, vector layout size assertions, memref copy tests across ranks/strides, print output tests, and shuffle/sort runtime symbol tests.
