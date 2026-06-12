# Research: sources/llvm-project/mlir/lib/Conversion/MemRefToSPIRV/MapMemRefStorageClassPass.cpp

## Purpose
This file maps numeric MemRef memory spaces to symbolic SPIR-V storage classes before MemRef-to-SPIR-V conversion. It supports Vulkan-style and OpenCL-style mappings and rewrites memref types and type-bearing attributes recursively.

## Important APIs/data structures
- `spirv::mapMemorySpaceToVulkanStorageClass` and `spirv::mapVulkanStorageClassToMemorySpace` define Vulkan numeric memory-space mappings.
- `spirv::mapMemorySpaceToOpenCLStorageClass` and `spirv::mapOpenCLStorageClassToMemorySpace` define OpenCL mappings.
- `spirv::MemorySpaceToStorageClassConverter` is a `TypeConverter` that rewrites ranked/unranked memrefs and function types.
- `spirv::getMemorySpaceToStorageClassTarget` creates a dynamic legality target requiring memrefs to carry `spirv::StorageClassAttr`.
- `spirv::convertMemRefTypesAndAttrs` uses `AttrTypeReplacer` to update types and attributes in an operation tree.
- `MapMemRefStorageClassPass` implements option handling, target environment detection, conversion, and legality checking.

## Control Flow
The pass chooses a memory-space map from command options or the nearest SPIR-V target environment. Kernel capability selects OpenCL mapping; Shader capability selects Vulkan mapping. It constructs a converter, recursively replaces memref types and type attributes, then walks all child operations to verify dynamic legality. Illegal remnants emit an operation error and fail the pass.

## Dependencies
The file depends on SPIR-V attributes, enums, dialect and target ABI utilities, builtin attributes/types, operation walking, function interfaces, LLVM range helpers, string utilities, and generated pass definitions from `Passes.h.inc`.

## Integration Points
This pass is usually a preparation step for MemRef-to-SPIR-V lowering because SPIR-V conversion expects memory spaces to be explicit `spirv::StorageClassAttr` values. It also exposes mapping functions for downstream callers that want to customize memory-space policy.

## Risks
Only integer memory-space attributes are mapped by default; custom dialect attributes return `std::nullopt`. Invalid `clientAPI` options fail initialization. Function signatures, region arguments, operands, results, and nested type attributes all participate in legality, so incomplete replacement can fail the pass after mutation. The diagnostic string says `clienAPI`, which may make option errors slightly harder to search for.

## Test/build signals
Tests should cover null memory space defaults, each Vulkan and OpenCL numeric mapping, target-env-driven map selection, function signature conversion, type attributes, and failure on unmapped memory spaces. Build signals include successful compilation against SPIR-V target environment and transform utility APIs.
