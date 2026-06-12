# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVTypes.h

## Purpose
Declares the MLIR SPIR-V dialect type hierarchy and the public type APIs used by SPIR-V ops, converters, parsers, verifiers, and layout utilities. It covers scalar/composite classification plus SPIR-V-specific aggregate, image, pointer, matrix, cooperative matrix, and ARM tensor types.

## Important APIs/data structures
- `spirv::SPIRVType` is the common base for SPIR-V-specific type queries, including scalar/vector classification, extension/capability collection, and byte-size queries.
- `ScalarType` and `CompositeType` classify builtin scalar/vector types and SPIR-V aggregate types; `CompositeType` exposes element access and compile-time element-count queries.
- Concrete type classes include `ArrayType`, `RuntimeArrayType`, `ImageType`, `PointerType`, `SampledImageType`, `SamplerType`, `NamedBarrierType`, `StructType`, `CooperativeMatrixType`, `MatrixType`, and `TensorArmType`.
- `StructType` is the richest structure: it supports literal and identified forms, member offsets, member/struct decorations, mutable body assignment via `trySetBody`, and hash hooks for decoration records.
- Matrix-like types implement `ShapedType::Trait`-style APIs (`getShape`, `cloneWith`, element access), allowing generic shaped-type code to interact with SPIR-V matrices and tensor extensions.

## Control flow
This header is declarative. Runtime control flow is implemented in the corresponding `.cpp` files and generated storage classes. The key flow implied here is type construction through `get`/`getChecked`, followed by invariant verification, then query methods used by conversion, verification, layout, and availability analysis. Identified `StructType` creation has a two-step flow: create by identifier, then set the body once when member information becomes available.

## Dependencies
The file depends on SPIR-V enum definitions, builtin type interfaces/types, diagnostics, locations, MLIR type support, and C++ tuple/integer utilities. It forward-declares detail storage classes to keep storage implementation out of the public header.

## Integration points
- SPIR-V op definitions and verifiers use these classes as operand/result type contracts.
- `TargetAndABI.h`, `SPIRVConversion.h`, and layout utilities rely on capability/extension/size and storage-class-aware type queries.
- Parser/printer and bytecode support rely on the `name` mnemonics and generated storage uniquing.
- Vulkan layout decoration code uses array, runtime array, matrix, and struct layout APIs.

## Risks
- Identified structs are mutable and can fail to set their body in multi-threaded races or when bodies conflict.
- Size calculation may return `std::nullopt`, so callers must not assume every SPIR-V type is statically sizeable.
- Extension/capability collections can contain duplicates and encode alternatives as arrays-of-arrays; careless consumers can over-constrain target requirements.
- Several types mirror SPIR-V extension features, so verifier coverage must keep pace with spec and availability changes.

## Test/build signals
Build coverage comes from SPIR-V dialect compilation and generated type storage integration. Useful tests are parser/printer round-trips for every type mnemonic, verifier failures for invalid sampled image/matrix/tensor shapes, struct decoration/offset tests, target availability checks, and conversion/layout tests that exercise size and capability queries.
