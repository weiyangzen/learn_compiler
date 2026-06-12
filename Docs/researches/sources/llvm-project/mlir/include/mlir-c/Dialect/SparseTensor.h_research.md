# Research: sources/llvm-project/mlir/include/mlir-c/Dialect/SparseTensor.h

## Purpose
This header declares C registration, encoding-attribute APIs, and pass declarations for the SparseTensor dialect.

## Important APIs/Data Structures
It registers `SparseTensor`/`sparse_tensor`, defines `MlirSparseTensorLevelType`, level-format and nondefault-property enums, and exposes `sparse_tensor.encoding` attribute predicates, constructor, name, level-rank/type/format accessors, dim-to-level and level-to-dim affine maps, position/coordinate widths, explicit/implicit values, structured N/M extraction, and level-type construction.

## Control Flow
C clients build a level-type array, optional affine maps and value attributes, create an encoding attribute, then inspect the encoding fields by level or metadata accessor. Level-type construction combines format, nondefault properties, and structured N/M parameters.

## Dependencies
Dependencies are `mlir-c/AffineMap.h`, `mlir-c/IR.h`, and generated SparseTensor transform pass declarations.

## Integration Points
It integrates sparse tensor layout metadata with C type/attribute workflows and sparse tensor passes.

## Risks
Risks include enum/bitmask compatibility with the C++ encoding representation, invalid level ranks or property combinations, null affine maps when mappings are expected, and misinterpreting explicit/implicit value attributes.

## Test/Build Signals
Build signals are exported declarations, enum ABI stability, and inclusion of `mlir/Dialect/SparseTensor/Transforms/Passes.capi.h.inc`.
