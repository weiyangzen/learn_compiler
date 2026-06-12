# Research: sources/llvm-project/mlir/tools/mlir-tblgen/EnumsGen.cpp

## Purpose
`EnumsGen.cpp` generates C++ enum declarations, definitions, parser/printer support, conversion helpers, bitwise operators, optional specialized attributes, and `DenseMapInfo` for MLIR ODS enum definitions.

## Important APIs/Data Structures
The file registers `gen-enum-decls` and `gen-enum-defs`. It uses `EnumInfo`, `EnumCase`, `Attribute`, `FmtContext`, and `tgfmt`. Important helpers include `emitEnumClass`, `emitParserPrinter`, `emitDenseMapInfo`, `emitMaxValueFn`, bit enum helpers such as `emitOperators`, string/symbol conversion functions for int and bit enums, `emitUnderlyingToSymFn*`, and `emitSpecializedAttrDef`.

## Control Flow
Declaration emission writes the enum class in its namespace, declares conversion functions, emits bit operators or max-value helpers, emits generic `stringifyEnum`/`symbolizeEnum` wrappers, optionally emits a specialized attribute class, then emits parser/printer support and `DenseMapInfo`. Definition emission emits string-to-symbol, symbol-to-string, underlying-value conversion, and specialized attribute method definitions. Parser/printer generation distinguishes normal enums, quoted/non-keyword cases, and new-style unquoted bit enums with `|` or `,` separators.

## Dependencies
The file depends on `FormatGen.h` for keyword validation, MLIR TableGen attribute/enum/format/gen wrappers, LLVM bit vectors, string utilities, `FormatVariadic`, raw streams, TableGen helpers, and diagnostics.

## Integration Points
Generated enum code is included by dialect headers and sources. `FieldParser` specializations integrate with attr/type custom assembly format parsing. `operator<<` integrates with LLVM streams. Specialized enum attributes integrate with MLIR `IntegerAttr`. `DenseMapInfo` enables enum use in LLVM dense maps.

## Risks
Enum case strings that are not valid assembly keywords require quoted printing and special parser behavior. New-style unquoted bit enums reject non-keyword cases and only support `|` or `,` separators. Functions that map underlying values are omitted for cases without explicit values. Specialized attr generation assumes an integer-like base attribute predicate and integer storage semantics.

## Test/Build Signals
Build coverage is from the `mlir-tblgen` target. Functional signals are `-gen-enum-decls` and `-gen-enum-defs` tests covering int enums, bit enums, keyword/non-keyword cases, optional parsers, specialized attrs, `DenseMapInfo`, and generated parser/printer round trips.
