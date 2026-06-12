# Research: sources/llvm-project/mlir/lib/TableGen/EnumInfo.cpp

## Purpose
This file implements wrappers for TableGen enum definitions used by MLIR generators. It exposes enum cases, enum attribute metadata, bit enum options, specialized attribute settings, and conversion function names.

## Important APIs/data structures
`EnumCase` wraps an enum-case `Record` and exposes `getSymbol()`, `getStr()`, `getValue()`, and `getDef()`. `EnumInfo` wraps an enum-info `Record` and exposes subclass predicates, enum attr conversion via `asEnumAttr()`, class and namespace names, summary/description, bit width, underlying type, symbol/string conversion function names, all cases, specialized attr settings, and bit enum print flags.

## Control Flow
Constructors validate expected superclass relationships using assertions. `EnumInfo::getAllCases()` reads the `enumerants` list of `DefInit` values and maps each to `EnumCase`. `asEnumAttr()` only returns an `Attribute` wrapper when the enum info derives from `EnumAttrInfo`.

## Dependencies
The file depends on `mlir/TableGen/EnumInfo.h`, `mlir/TableGen/Attribute.h`, and LLVM TableGen `Record`, `Init`, and `DefInit` APIs.

## Integration Points
MLIR enum generators use `EnumInfo` to emit C++ enum classes, parser/printer helpers, symbol conversion functions, and specialized enum attributes. Attribute generators use `asEnumAttr()` to bridge enum metadata into attribute metadata.

## Risks
The wrappers assume TableGen records are well-formed and assert on misuse. `getAllCases()` assumes enumerants are def initializers. Specialized attribute fields are read directly, so changes in TableGen schema require matching updates here.

## Test/build signals
Enum codegen tests and compilation of generated enum attribute code are the useful signals. Changes here usually appear as altered generated enum declarations, conversion functions, or parser/printer behavior.
