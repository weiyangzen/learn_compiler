# Research: sources/llvm-project/mlir/include/mlir/Dialect/AMDGPU/Utils/MemorySpaceUtils.h

## Purpose
Provides inline predicates for classifying AMDGPU-related memory-space attributes.

## Important APIs/data structures
`isGlobalMemorySpace(Attribute, bool allowFlat)`, `isWorkgroupMemorySpace(Attribute)`, and `isFatRawBufferMemorySpace(Attribute)` accept modern address-space attributes and deprecated integer attributes.

## Control flow
Each predicate handles null memory space first, checks dialect-specific address-space attributes, then falls back to integer codes behind `LLVM_UNLIKELY`.

## Dependencies
Includes AMDGPU and GPU dialect headers, builtin attributes, MLIR support, and compiler hint support.

## Integration points
Used by AMDGPU transformations/lowerings that need to recognize global, workgroup/LDS, flat, and fat raw buffer memory spaces while accepting older IR.

## Risks
Integer memory-space compatibility is intentionally retained; incorrect legacy numeric assumptions can preserve ambiguous IR behavior. Null memory space means flat only for `isGlobalMemorySpace` when `allowFlat` is true.

## Test/build signals
Tests should exercise GPU address-space attrs, AMDGPU address-space attrs, integer fallbacks `0`, `1`, `3`, and `7`, and null memory-space handling.
