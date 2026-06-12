# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/Utils/LayoutUtils.h

## Purpose
Declares utilities for applying and validating Vulkan layout decorations on SPIR-V composite types.

## Important APIs/data structures
- `VulkanLayoutUtils::decorateType(spirv::StructType)` returns a struct type with layout decorations.
- `VulkanLayoutUtils::isLegalType(Type)` checks whether composite types requiring layout information are legal for relevant SPIR-V storage classes.
- Private overloads compute decorated versions and size/alignment for vectors, arrays, matrices, runtime arrays, and structs.
- `Size` is a `uint64_t` byte size/alignment unit.

## Control flow
Layout decoration recursively walks composite types, computing base alignment and byte size and attaching offset/stride decorations where needed. Legality checks reject dynamically illegal composite types lacking required layout metadata.

## Dependencies
Depends on MLIR `Type`/`VectorType` declarations and SPIR-V array/runtime-array/struct/matrix type declarations.

## Integration points
Used by the SPIR-V composite type layout pass and by conversion/verification paths that must satisfy Vulkan storage-buffer, physical-storage-buffer, uniform, and push-constant layout rules.

## Risks
- The utility intentionally uses base alignment even when scalar alignment is available, which may be conservative but affects layout.
- Incorrect size/alignment propagation can produce overlapping offsets or invalid strides.
- Runtime arrays have incomplete size information and require special handling.

## Test/build signals
Tests should verify struct offsets, array/matrix strides, nested composites, runtime arrays, and legality for undecorated composites in Vulkan-relevant storage classes.
