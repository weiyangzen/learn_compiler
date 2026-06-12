# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/IR/LinalgBase.td

## Purpose
Defines the base TableGen declarations for the Linalg dialect and common Linalg enum attributes.

## Important APIs/data structures
- `Linalg_Dialect` declares dialect name `linalg`, namespace `::mlir::linalg`, dependent dialects, default attribute parsing, canonicalizer, operation attribute verification, and constant materializer support.
- Dialect extra declarations expose `kMemoizedIndexingMapsAttrName` and `RegionBuilderFunType`.
- `namedStructuredOpRegionBuilders` maps named structured op names to region builders.
- Enum attributes include `ElementwiseKindAttr`, `UnaryFnAttr`, `BinaryFnAttr`, `TernaryFnAttr`, `TypeFnAttr`, `IteratorTypeEnum`, and `IteratorTypeArrayAttr`.

## Control flow
TableGen expands dialect and attribute definitions into generated C++ declarations/definitions. At runtime, the dialect can look up a named structured op region builder by operation name through `getRegionBuilder`.

## Dependencies
Includes structured ops utilities, `LinalgEnums.td`, `EnumAttr.td`, and `OpBase.td`.

## Integration points
This file is included by Linalg op and documentation TableGen files. It establishes the common dialect object and attribute types used by generated Linalg operations.

## Risks
Dependent dialect declarations must stay aligned with operations generated in other Linalg TableGen files. The region-builder map is private dialect state; missing registrations for named ops would prevent region construction. The memoized indexing-map attribute name is a cross-component contract.

## Test/build signals
TableGen generation of Linalg dialect and enum attributes is the primary build signal. Parser/printer tests for enum attributes and named structured op construction validate the generated behavior indirectly.
