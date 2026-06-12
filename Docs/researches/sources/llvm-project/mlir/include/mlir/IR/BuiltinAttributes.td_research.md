# Research: sources/llvm-project/mlir/include/mlir/IR/BuiltinAttributes.td

## Purpose
`BuiltinAttributes.td` is the TableGen definition file for builtin MLIR attributes. It specifies syntax, storage parameters, builders, verifiers, interfaces, and extra C++ declarations for core attributes needed to represent MLIR IR.

## Important APIs/Data Structures
The base `Builtin_Attr` binds attribute definitions to `Builtin_Dialect`. Defined attributes include affine map, array, dense array, dense typed elements, dense string elements, dense resource elements, dictionary, float, integer, integer set, opaque, sparse elements, string, symbol ref, type, and unit attributes.

Important interface attachments include `TypedAttrInterface` for typed literals, `ElementsAttrInterface` for dense/sparse shaped constants, `BlobAttrInterface` for raw data, `MemRefLayoutAttrInterface` for affine map layout attributes, and `OpAsmAttrInterface` for aliasing. The file declares custom storage and builders for dense raw data, dictionary sorting, integer/float verification, sparse COO storage, symbol reference paths, and string/type/unit conveniences.

## Control Flow
TableGen consumes this file to generate C++ classes, builders, parser/printer hooks, accessors, and verifier declarations in `BuiltinAttributes.h.inc` and related generated outputs. Attribute construction generally flows through declared builders that infer `MLIRContext` from parameters, normalize special cases such as `i1` integer attributes to `BoolAttr`, and enforce shaped or type invariants through generated or out-of-line verifiers.

Dense typed attributes declare iterable C++ type tuples and forward element iteration to the C++ `DenseElementsAttr` implementation. Sparse attributes use dense indices and dense values, then generate iterator values by materializing zeros for missing positions.

## Dependencies
The file includes `AttrTypeBase.td`, `BuiltinDialect.td`, `BuiltinAttributeInterfaces.td`, and `OpAsmInterface.td`. Generated C++ depends on affine maps, integer sets, shaped types, dense elements support, symbol infrastructure, `APInt`, `APFloat`, resource handles, parser/printer APIs, and MLIR context uniquing.

## Integration Points
`BuiltinAttributes.h` includes the generated classes. `BuiltinDialect` registers the generated attributes. Bytecode definitions in `BuiltinDialectBytecode.td` encode the same attribute families. Builders and dialect parsers use these definitions for textual IR construction. Memref types integrate with `AffineMapAttr` through `MemRefLayoutAttrInterface`.

## Risks
Changing mnemonics, parameters, or generated storage affects textual IR, bytecode compatibility, and C++ ABI/API. Dense storage is sensitive to element bit widths and endian conversion. Dictionary attributes require sorted unique names. Sparse attributes require matching index/value shapes and static shaped result types. Opaque attributes have limited semantic utility beyond equality.

## Test/Build Signals
Build signals include successful TableGen generation and compilation of builtin attribute registrations. Tests should cover textual parse/print round trips, verifier failures for invalid types or shapes, dense raw data and endian paths, dictionary sorting/duplicate detection, sparse COO iteration, resource blob access, alias printing, and bytecode compatibility with every defined attribute.
