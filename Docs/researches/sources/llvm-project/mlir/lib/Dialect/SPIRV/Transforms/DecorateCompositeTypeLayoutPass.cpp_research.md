# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/Transforms/DecorateCompositeTypeLayoutPass.cpp

## Purpose
This file implements a pass that decorates SPIR-V composite types used by selected storage classes with Vulkan layout information, satisfying shader validation rules for buffers, uniforms, push constants, and physical storage buffers.

## Important APIs/data structures
Patterns include `SPIRVGlobalVariableOpLayoutInfoDecoration`, `SPIRVAddressOfOpLayoutInfoDecoration`, and `SPIRVPassThroughConversion` for `AccessChainOp`, `LoadOp`, and `StoreOp`. The pass uses `VulkanLayoutUtils::decorateType` and `VulkanLayoutUtils::isLegalType`.

## Control flow
Global variables are rewritten by decorating the pointee struct type and rebuilding the pointer type while preserving non-`type` attributes. Address-of ops are rewritten to pick up the updated variable type. Access, load, and store ops are pass-through conversions to update operand types. `runOnOperation` builds a conversion target, marks SPIR-V dialect legal, dynamically rejects globals/address/users with undecorated types, and applies full conversion to each nested `spirv::ModuleOp`.

## Dependencies
The file depends on SPIR-V dialect and ops, func ops, layout utilities, dialect conversion, and LLVM formatting.

## Integration points
It bridges type conversion and Vulkan ABI requirements. `LowerABIAttributesPass` also uses `VulkanLayoutUtils`, so this pass must stay consistent with ABI-created global variable types.

## Risks
The global-variable pattern assumes the pointee is a `spirv::StructType`; unexpected pointer shapes will assert before graceful failure. Identified structs cannot be redecorated by `VulkanLayoutUtils` and return null. Only direct operand paths through address-of are considered for dynamic legality.

## Test/build signals
Tests should cover storage classes requiring offsets, already-legal types, address-of/load/store type updates, unsupported identified structs, and nested `spirv.module` conversion failure propagation.
