# Research: sources/llvm-project/mlir/include/mlir/Dialect/XeGPU/IR/XeGPUAttrs.td

## Purpose
This TableGen file defines XeGPU attributes, memory/cache/fence enums, distribution layout interfaces, layout/slice/range/memory-layout attributes, and an operation interface for anchor layout access.

## Important APIs/Data Structures
`XeGPU_BlockTensorDescAttr` describes tensor descriptor properties such as memory space, array length, and boundary checking. Enum attributes cover memory space, cache policy, and fence scope. `DistributeLayoutAttr` is a rich attribute interface for workgroup/subgroup/lane availability, rank, subgroup count, effective layout/data/order queries, layout derivation, ID delinearization, distributed coordinate/shape computation, compatibility checks, slicing, transposition, and equality. `XeGPU_LayoutAttr` stores `sg_layout`, `sg_data`, `inst_data`, `lane_layout`, `lane_data`, and `order`. `XeGPU_SliceAttr` wraps a parent layout and sliced dimensions. `XeGPU_RangeAttr` stores a half-open range. `XeGPU_MemLayoutAttr` stores named memory-layout attributes. `AnchorLayoutInterface` gives ops `getAnchorLayout` and `setAnchorLayout`.

## Control Flow
Several interface methods include inline method bodies. `computeDistributedShape` chooses subgroup or lane layout levels and checks divisibility or wrap-around conditions. `isDistributable` phases through workgroup distribution, optional instruction data, then lane distribution. `LayoutAttr` and `SliceAttr` methods derive effective arrays, drop hierarchy levels, and delegate more complex transformations to generated declarations implemented elsewhere.

## Dependencies
The file includes `XeGPUDialect.td`, attribute/type base definitions, and enum attribute support. It relies on MLIR attribute classes such as `DenseI32ArrayAttr`, `DenseI64ArrayAttr`, `IntegerAttr`, `BoolAttr`, `DictionaryAttr`, and `ArrayAttr`, plus C++ utilities referenced in generated method bodies.

## Integration Points
Generated attributes and interfaces are included by `XeGPU.h`. Layout attributes are attached to tensor descriptors and layout-aware operations, while `AnchorLayoutInterface` lets operations expose a canonical layout for propagation or verification.

## Risks
Distribution semantics are complex and dimension-sensitive. Incorrect effective order, slice flattening, or divisibility logic can produce wrong lane/subgroup mapping. Default values for `BlockTensorDescAttr` and layout optional fields affect parsing and verification. The inline `isDistributable` algorithm assumes the hierarchy phases are applied in the intended order.

## Test/Build Signals
Build should generate attribute definitions, enum definitions, attr interface code, and op interface code. Tests should parse/print all attributes, verify invalid layouts/ranges, exercise layout distribution shape calculations, slice flattening and effective arrays, cache/memory/fence enum spelling, and anchor layout interface use.
