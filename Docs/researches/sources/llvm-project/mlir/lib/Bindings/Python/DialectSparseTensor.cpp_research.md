# Research: sources/llvm-project/mlir/lib/Bindings/Python/DialectSparseTensor.cpp

## Purpose
`DialectSparseTensor.cpp` exposes sparse tensor encoding attributes and level-format enums to Python. It allows Python code to build and inspect `sparse_tensor.encoding` attributes, including level types, affine maps, pointer/coordinate widths, explicit/implicit values, and structured sparsity metadata.

## Important APIs/data structures
- `PySparseTensorLevelFormat` maps dense, n-out-of-m, compressed, singleton, and loose-compressed level formats.
- `PySparseTensorLevelPropertyNondefault` maps non-default level properties: non-ordered, non-unique, and SOA.
- `EncodingAttr` is a `PyConcreteAttribute` for sparse tensor encoding attributes.
- `EncodingAttr.get(lvl_types, dim_to_lvl, lvl_to_dim, pos_width, crd_width, explicit_val=None, implicit_val=None, context=None)` constructs an encoding.
- `EncodingAttr.build_level_type` combines a format, property list, and optional structured `n`/`m` into a level type.
- Properties expose level types, affine maps, widths, explicit/implicit values, structured `n`/`m`, and level formats.

## Control Flow
Module population first binds enum classes, then binds `EncodingAttr`. Construction converts optional affine maps and attributes to null C handles when absent, then calls `mlirSparseTensorEncodingAttrGet`. Property accessors call C API getters, returning `None` for null optional fields and downcasting returned attributes where possible.

## Dependencies
- `mlir-c/Dialect/SparseTensor.h` supplies encoding APIs, enum values, and level-type helpers.
- `mlir-c/AffineMap.h` and `mlir-c/IR.h` provide affine map and attribute handles.
- `IRCore.h`, `Nanobind.h`, and adaptors provide Python wrapper infrastructure.

## Integration Points
The binding integrates sparse tensor encoding construction with Python tensor type creation and parsing. It also connects to affine map bindings for dimension/level mappings and generic attribute bindings for explicit/implicit values.

## Risks
- `structured_n` and `structured_m` read the last level type; an empty level list would risk invalid access if not rejected by the C API.
- Optional values are only type-erased `PyAttribute`; semantic compatibility with element types is not checked here.
- Enum integer behavior uses nanobind enum flags/arithmetic for level formats; changes in underlying C enum values must stay synchronized.

## Test/build signals
Tests should build encodings with and without affine maps, explicit/implicit values, different level formats/properties, and n-out-of-m structured metadata. Round-trip tests through tensor type parsing/printing are important. Build failures indicate sparse tensor C API changes.
