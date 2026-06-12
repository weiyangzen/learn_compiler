# Research: sources/llvm-project/mlir/test/lib/Dialect/GPU/TestGpuMemoryPromotion.cpp

## Purpose
Provides a GPU test pass for promoting memory buffers to workgroup memory.

## Important APIs/Data Structures
- `TestGpuMemoryPromotionPass` is the pass wrapper.
- `promoteToWorkgroupMemory` performs the core transformation.
- Uses GPU, MemRef, SCF, SPIR-V, and Affine dialect types/ops as surrounding IR dependencies.

## Control Flow
The pass walks suitable GPU operations/allocations and invokes the memory-promotion helper. Generated workgroup-memory operations are inserted into the IR.

## Dependencies
- Affine, GPU, MemRef, SCF, SPIR-V dialects, GPU memory promotion transforms, attributes, and Pass support.

## Integration Points
- Registered by `registerTestGpuMemoryPromotionPass()`.
- Part of the GPU test pass library.

## Risks
- Promotion changes address space and synchronization assumptions; tests must check both allocation placement and use rewriting.
- Only patterns supported by `promoteToWorkgroupMemory` are covered.

## Test/Build Signals
Test signal is memref allocation/use rewritten into GPU workgroup memory form.
