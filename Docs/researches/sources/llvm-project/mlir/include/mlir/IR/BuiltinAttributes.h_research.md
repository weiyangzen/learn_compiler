# Research: sources/llvm-project/mlir/include/mlir/IR/BuiltinAttributes.h

## Purpose
`BuiltinAttributes.h` declares the public C++ API for MLIR builtin attributes. It combines hand-written helpers for dense element storage, dense arrays, resource-backed elements, booleans, flat symbol refs, and typed dense integer/float subclasses with TableGen-generated attribute classes from `BuiltinAttributes.h.inc`.

## Important APIs/Data Structures
`DenseElementsAttr` is the central dense vector/tensor attribute wrapper. It provides factories from `Attribute`, integer, floating, complex, boolean, string, `APInt`, `APFloat`, raw buffers, and initializer lists. It exposes typed iteration through `tryGetValues<T>`, `getValues<T>`, `value_begin<T>`, and specialized iterators for raw elements, bools, APInts, complex APInts, APFloats, complex APFloats, and attribute materialization.

`SplatElementsAttr` is a classof wrapper for dense splats. `DenseArrayAttrImpl<T>` provides flat `ArrayRef<T>` access, parsing, printing, and typed aliases such as `DenseI64ArrayAttr`. `DenseResourceElementsAttrBase<T>` validates and exposes resource-backed dense data. `BoolAttr` wraps signless i1 integer attributes. `FlatSymbolRefAttr` is a single-segment `SymbolRefAttr`. `DenseFPElementsAttr` and `DenseIntElementsAttr` add typed mapping and begin/end conveniences.

## Control Flow
Dense construction routes through static factories that validate shaped static vector/tensor types, element kinds, bit widths, and raw-buffer sizes. Typed iteration first checks whether the requested C++ type is compatible with the element type and storage representation, then creates an iterator range over raw bytes or mapped attributes. Mutation utilities such as `reshape`, `resizeSplat`, `bitcast`, and `mapValues` return new uniqued attributes rather than mutating storage.

TableGen-generated classes included in the middle of the file provide the underlying builtin attribute definitions, accessors, verifiers, and storage hooks.

## Dependencies
The header includes `BuiltinAttributeInterfaces.h`, `mlir/Support/Complex.h`, LLVM `APFloat`, and `Sequence`. It depends on generated `BuiltinAttributes.h.inc`, builtin dialect resource handles, shaped types, affine maps, integer sets, symbol traits, `AsmParser`, `AsmPrinter`, and MLIR context uniquing.

## Integration Points
Builders in `Builders.h`, parsers/printers, bytecode encoders, operation attributes, constant folding, and dialect conversions all consume these attributes. `ElementsAttrInterface` lets dense and sparse attributes share generic iteration. `BlobAttrInterface` connects dense arrays/resources to byte-level serialization. Symbol infrastructure consumes `FlatSymbolRefAttr` and `SymbolRefAttr`.

## Risks
Dense raw buffers are compact and type-sensitive; wrong bit widths, signedness, endian conversion, or shape counts can corrupt interpretation. Attribute iteration over materialized `Attribute` values can be much slower than raw iteration. `IntegerAttr` conversion to bool is special-cased through `BoolAttr`. Resource-backed attributes may lack loaded blob data, so callers must handle `std::nullopt`. Deprecated aliases can hide API migrations.

## Test/Build Signals
Build signals include successful generation of `BuiltinAttributes.h.inc` and explicit template instantiations for dense arrays/resources. Tests should cover dense construction from all supported scalar categories, raw-buffer validation, splat detection, reshape/bitcast/mapValues, sparse zero materialization, dictionary sorting and duplicate checks, bool/integer conversions, symbol-ref classof behavior, parser/printer round trips, and bytecode round trips for every builtin attribute family.
