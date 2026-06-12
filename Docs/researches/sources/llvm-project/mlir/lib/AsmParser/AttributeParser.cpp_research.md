# Research: sources/llvm-project/mlir/lib/AsmParser/AttributeParser.cpp

## Purpose
`AttributeParser.cpp` implements parsing of MLIR textual attributes, including builtin scalar attributes, dictionaries, symbol references, location attributes, dense/sparse elements, dense arrays, dense resources, strided layouts, distinct attributes, and dialect/alias attributes delegated through `parseExtendedAttr`.

## Important APIs/data structures
- `Parser::parseAttribute` is the central dispatcher over token kind.
- Optional variants parse generic attributes and typed variants (`ArrayAttr`, `StringAttr`, `SymbolRefAttr`).
- `parseAttributeDict` fills a `NamedAttrList`, detects duplicate keys, supports implicit unit attributes, and lazy-loads dialects for dotted names.
- Numeric helpers include `parseFloatAttr`, `buildAttributeAPInt`, and `parseDecOrHexAttr`.
- `TensorLiteralParser` parses nested dense element literals, infers shape, stores element tokens, and constructs typed `DenseElementsAttr` values.
- `DenseArrayElementParser` parses builtin dense array element streams and builds raw dense array storage.
- Specialized parsers handle `dense`, `dense_resource`, `array`, `sparse`, `strided`, and `distinct`.

## Control Flow
`parseAttribute` switches on the current token. Simple tokens produce builtin attributes immediately; composite forms consume delimiters and recursively parse elements. Symbol references record nested `@foo::@bar` source ranges into `AsmParserState`. Numeric parsing consumes an optional explicit type or defaults to `i64`/`f64`, then validates signedness, bit width, and float semantics. Dense element parsing first captures literal shape/content, parses or infers the shaped type, then materializes the correctly typed dense attribute. Sparse attributes parse indices, values, and type; strided attributes parse offset/stride metadata; distinct attributes intern by numeric id in parser symbol state.

## Dependencies
This file depends on `Parser.h`, `AsmParserState`, affine map/integer set support, builtin attributes and types, builtin dialect names, shaped type interfaces, and `DialectResourceBlobManager`. It relies on type parsing from the broader parser and dialect attribute parsing from `DialectSymbolParser.cpp`.

## Integration Points
Operation parsing uses this file for attribute dictionaries, generic operation properties, locations through `loc(...)`, metadata resource entries, and custom parser fallbacks. `AsmParserImpl.h` exposes these functions to dialect and op parsers. `ParserState::symbols` stores alias definitions, distinct attributes, and dialect resource handles used here.

## Risks
Dense element parsing has high edge-case density: shape inference, splat detection, empty tensors, hex blobs, string tensors, and element type conversion all must agree. Integer parsing must reject overflow while allowing leading-zero truncation when safe. Dotted dictionary keys lazy-load dialects, which can affect parse behavior. Symbol reference parsing temporarily rewinds lexer state when `:` is not part of `::`, so token-position handling is delicate.

## Test/build signals
The file is built into `MLIRAsmParser`. Good signals are MLIR parser tests for attribute grammar, duplicate dictionary keys, nested symbol references, numeric overflow, dense/sparse elements, dense resource blobs, dense arrays, strided layouts, distinct attributes, location attributes, and generic/custom operation attribute dictionaries.
