# Research: sources/llvm-project/mlir/lib/ABI/ABITypeMapper.cpp

## Purpose
Implements `ABITypeMapper`, converting MLIR types into LLVM ABI library type descriptors using MLIR `DataLayout`.

## Important APIs/data structures
`ABITypeMapper::map` dispatches to typed helpers for integer, float, index, vector, memref, and none types. It uses an ABI type builder backed by an allocator. Helper functions produce ABI integer, float, vector, pointer, and void types.

## Control Flow
Mapping first checks common MLIR builtin type classes. Unknown dialect-specific types fall back to data layout size and ABI alignment and are represented as unsigned integer ABI types of the fixed bit width. Vectors multiply static shape dimensions into a fixed element count. Memrefs are mapped as pointers with size/alignment from data layout and integer memory space attributes as address spaces.

## Dependencies
Depends on `mlir/ABI/ABITypeMapper.h`, `DataLayout`, MLIR builtin type classes, LLVM `APFloat` semantics, `Align`, and LLVM ABI type support.

## Integration Points
ABI classification and ABI rewrite logic can use this mapper to translate MLIR signature types into target-independent LLVM ABI descriptors. Dialect-specific types integrate by implementing `DataLayoutTypeInterface`.

## Risks
The implementation assumes fixed type sizes with `getFixedValue`; scalable vectors or non-fixed sizes would be problematic. Vector shape multiplication assumes static dimensions. Memref mapping is pointer-like and only extracts address space from integer memory-space attributes.

## Test/build signals
The file is built into `MLIRABI`. Tests should cover signed/signless integers, floats with semantics, index size from data layout, multi-dimensional vectors, memref address spaces, `NoneType`, and dialect-specific data-layout-backed types.
