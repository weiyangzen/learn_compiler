# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/Utils/LayoutUtils.cpp

## Purpose
This file implements Vulkan layout utilities for decorating SPIR-V composite types with explicit offsets and strides.

## Important APIs/data structures
The main API is `VulkanLayoutUtils::decorateType`, overloaded for `spirv::StructType`, generic `Type`, `VectorType`, `spirv::ArrayType`, `spirv::MatrixType`, and `spirv::RuntimeArrayType`. Supporting APIs are `getScalarTypeAlignment` and `isLegalType`. Size/alignment are propagated through out parameters.

## Control flow
Struct decoration recursively decorates each member, aligns the current offset to the member alignment, records offset info, accumulates size, and aligns the final struct size to max member alignment. Scalars size to their alignment; vectors align to twice scalar alignment for 2 elements and four times for 3/4 elements; arrays and runtime arrays set stride to decorated element size; matrices preserve matrix type after computing scalar-derived size/alignment. `isLegalType` checks whether pointer-to-struct types in layout-sensitive storage classes have offsets.

## Dependencies
The implementation depends on `LayoutUtils.h`, SPIR-V type definitions, and LLVM `alignTo`.

## Integration points
`DecorateCompositeTypeLayoutPass` and `LowerABIAttributesPass` use these utilities to satisfy Vulkan layout requirements for globals and entry-point ABI variables.

## Risks
Identified structs cannot be redecorated because they are uniqued by identifier, so `decorateType` returns null for them. Pointer layout decoration is unsupported. Runtime array size uses max-size sentinel and asserts it is the final struct member. Matrix layout handling preserves the original column type and only computes size/alignment.

## Test/build signals
Tests should verify scalar/vector/array/runtime-array/matrix/struct offsets and strides, empty structs, layout-sensitive storage class legality, unsupported identified structs, unsupported pointer members, and runtime array final-member assumptions.
