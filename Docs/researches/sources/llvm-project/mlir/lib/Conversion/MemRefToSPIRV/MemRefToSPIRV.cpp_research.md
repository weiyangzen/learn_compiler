# Research: sources/llvm-project/mlir/lib/Conversion/MemRefToSPIRV/MemRefToSPIRV.cpp

## Purpose
This file implements MemRef dialect rewrite patterns for SPIR-V lowering. It converts allocation, deallocation, load, store, atomic RMW, casts, reinterpret casts, image loads, and pointer extraction into SPIR-V operations using `SPIRVTypeConverter`.

## Important APIs/data structures
- `populateMemRefToSPIRVPatterns` registers all MemRef-to-SPIR-V rewrite patterns.
- `AllocaOpPattern` lowers function-storage allocas to `spirv::VariableOp`.
- `AllocOpPattern` lowers supported workgroup allocations to `spirv::GlobalVariableOp` plus `spirv::AddressOfOp`.
- `DeallocOpPattern` erases supported deallocations.
- `LoadOpPattern`, `IntLoadOpPattern`, `ImageLoadOpPattern`, `StoreOpPattern`, and `IntStoreOpPattern` handle scalar, integer bitwidth, and image access cases.
- `AtomicRMWOpPattern` lowers integer atomics directly or emulates sub-element-width bitwise atomics with wider atomic ops.
- `MemoryRequirements` captures SPIR-V `MemoryAccessAttr` and alignment attributes.
- `MemorySpaceCastOpPattern`, `ReinterpretCastPattern`, `CastPattern`, and `ExtractAlignedPointerAsIndexOpPattern` handle pointer and memref view-style operations.

## Control Flow
Utility functions compute bit offsets for packed integer storage, adjust access chains for unsupported narrow storage widths, cast booleans, determine allocation support, choose atomic scope and memory semantics, and extract storage pointer element types. Rewrite patterns first validate storage class, element type, shape, and target capability constraints. They then ask the SPIR-V type converter for pointer types, create access chains or image coordinates, compute memory access attributes, and replace or erase the source MemRef operations.

## Dependencies
The implementation depends on Arith atomic kinds, MemRef operations, SPIR-V attributes/enums/ops/types, SPIR-V conversion utilities, builtin types and attributes, MLIR visitors, and standard C++ utilities for limits, assertions, and optionals.

## Integration Points
`MemRefToSPIRVPass.cpp` calls `populateMemRefToSPIRVPatterns` inside a SPIR-V conversion target. The storage-class mapping pass is an important upstream integration because most patterns require memref memory spaces to already be SPIR-V storage classes.

## Risks
Allocation support is intentionally narrow: static shape, supported element types, and Workgroup or Function storage only. Kernel capability blocks packed sub-element load/store and atomic emulation because `PtrAccessChain` bitcasting is unsupported. Integer packing assumes linearized 1-D access chains with two indices. Image lowering currently supports ranked scalar memrefs and sampled images, with row-major/permutation assumptions. Physical storage buffers require aligned memory access metadata.

## Test/build signals
Tests should include workgroup globals, function allocas, storage-buffer and workgroup loads/stores, narrow integer and boolean load/store packing, image fetch lowering, memory-space cast under Kernel capability, reinterpret casts with zero and nonzero offsets, and atomic RMW lowering including unsupported sub-element kinds. Build signals come from successful linkage with SPIR-V dialect and conversion utilities.
