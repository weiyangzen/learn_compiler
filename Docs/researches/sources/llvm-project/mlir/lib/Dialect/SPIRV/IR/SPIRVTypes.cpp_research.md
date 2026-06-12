# Research: sources/llvm-project/mlir/lib/Dialect/SPIRV/IR/SPIRVTypes.cpp

## Purpose
This file implements the concrete type system for the MLIR SPIR-V dialect. It defines storage, construction, validation, capability/extension deduction, sizing, and dialect registration for SPIR-V-specific types plus builtin integer/float/vector types accepted by SPIR-V.

## Important APIs/data structures
Key types include `spirv::ArrayType`, `CooperativeMatrixType`, `ImageType`, `PointerType`, `RuntimeArrayType`, `SampledImageType`, `SamplerType`, `NamedBarrierType`, `StructType`, `MatrixType`, and `TensorArmType`. `TypeExtensionVisitor` and `TypeCapabilityVisitor` are the central requirement collectors and recursively visit nested element/pointee/member types with storage-class context. Storage classes use `TypeStorage` subclasses with compact keys; `StructTypeStorage` supports both immutable literal structs and mutable identified structs via `trySetBody`.

## Control flow
Type factory methods construct uniqued storage and expose accessors. Validation hooks reject invalid sampled images, matrix shapes/column types, and ARM tensor shapes. Capability and extension queries dispatch through visitors using `TypeSwitch`, recursively descending through composites and pointers. `SPIRVType::getSizeInBytes` handles scalar, array, vector, and ARM tensor sizing where physical size is knowable.

## Dependencies
The implementation depends on SPIR-V dialect headers, enum helper APIs such as `getCapabilities`/`getExtensions`, builtin MLIR types, `TypeSwitch`, `SmallDenseSet`, and LLVM support utilities.

## Integration points
`SPIRVDialect::registerTypes()` registers all dialect-owned types. Conversion and VCE passes call `SPIRVType::getExtensions` and `getCapabilities` to validate target environments. Layout and ABI code rely on struct offsets, array strides, pointer storage classes, and size calculations.

## Risks
Requirement deduction is sensitive to storage-class context; missing propagation through pointers can under-declare 8/16-bit storage capabilities. `StructType` identified bodies are mutable but only once with matching content, so conflicting decorations fail. Array size calculation includes both element size and stride, which may need careful interpretation. `ImageTypeStorage` bitfields depend on enum max values.

## Test/build signals
Build coverage comes through the SPIR-V dialect library. Good behavioral tests would exercise type parsing/printing, invalid matrices/sample images/tensors, recursive structs, storage-specific scalar capabilities, image capability combinations, and VCE updates for new type features.
