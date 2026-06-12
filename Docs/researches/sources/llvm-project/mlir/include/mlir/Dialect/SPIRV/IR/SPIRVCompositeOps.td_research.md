# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/IR/SPIRVCompositeOps.td

## Purpose
Defines SPIR-V composite construction, extraction, insertion, and vector component manipulation operations for MLIR. These correspond to the SPIR-V composite instruction family.

## Important APIs/Data Structures
The file defines `CompositeConstruct`, `CompositeExtract`, `CompositeInsert`, `VectorExtractDynamic`, `VectorInsertDynamic`, and `VectorShuffle`. Important data structures are variadic constituent operands, `I32ArrayAttr` indices/components, `SPIRV_Composite` result/operand constraints, and vector/scalar matching traits. `CompositeExtract` and `CompositeInsert` provide builders that accept `ArrayRef<int32_t>` indices.

## Control Flow
No runtime control flow is implemented. Each operation is a pure SSA value transformation. Index-based operations use attributes to describe static traversal through composite types, while dynamic vector extract/insert use integer SSA indices. `VectorShuffle` selects components from the logical concatenation of two vectors.

## Dependencies
The file includes `SPIRVBase.td` and `SideEffectInterfaces.td`. It depends on SPIR-V type predicates for composites, vectors, scalars, and generic SPIR-V types, plus MLIR traits such as `TypesMatchWith`, `AllTypesMatch`, and `AllElementTypesMatch`.

## Integration Points
Generated parser/printer support is centered on compact custom-looking assembly forms: extract/insert index lists, vector indexing syntax, and shuffle component arrays. `CompositeExtract` has a folder, enabling constant/composite simplifications. `CompositeExtract` and `CompositeInsert` are usable in spec constants, so they integrate with SPIR-V specialization constant handling.

## Risks
The file relies on declarative constraints for many type relationships and marks dynamic vector extract/insert with `hasVerifier = 0`; bounds and undefined behavior are documented but not locally enforced. Composite index validation is subtle because indices walk nested arrays, structs, vectors, matrices, and cooperative matrices. `VectorShuffle` must accept `0xFFFFFFFF` as an undefined component while rejecting other out-of-range selectors.

## Test/Build Signals
Build signals are generated op classes and builders for index-based operations. Test signals should include parse/print round trips for nested index lists, folding for `CompositeExtract`, validation of constituent/result shapes, dynamic vector index syntax, and shuffle component arrays including repeated and undefined components.
