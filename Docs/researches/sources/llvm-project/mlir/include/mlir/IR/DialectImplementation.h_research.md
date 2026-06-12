# Research: sources/llvm-project/mlir/include/mlir/IR/DialectImplementation.h

## Purpose
`DialectImplementation.h` provides helper classes and parsing templates used when implementing dialect-specific attribute and type assembly formats.

## Important APIs/Data Structures
- `DialectAsmPrinter` is a pure-virtual base exposing assembly-printer hooks for dialect `printAttribute` and `printType`.
- `DialectAsmParser` extends `AsmParser` and adds `getFullSymbolSpec` for obtaining the full symbol text being parsed.
- `FieldParser<T>` is a specialization point used by generated parsers to parse custom parameter/storage field types.
- Built-in `FieldParser` specializations parse MLIR attributes, MLIR types, integral values/APInt, `std::string`, optional attributes, optional integers, push-back containers, and `AffineMap`.
- Internal `HasStaticDialectName` detects attribute classes with a static `dialectName` and loads that dialect before fallback attribute parsing.

## Control Flow
Generated attribute/type parsers call `FieldParser<T>::parse(parser)` for each custom field. The selected specialization invokes the appropriate `AsmParser` method, returns `FailureOr<T>`, and accumulates container elements via comma-separated parsing when a push-back container is detected. Attribute parsing may eagerly load the owning dialect when the attribute class exposes a static dialect name.

## Dependencies
- Includes `OpImplementation.h` and type traits.
- Uses `AsmParser`, `AsmPrinter`, `FailureOr`, `OptionalParseResult`, `Attribute`, `Type`, `AffineMap`, `MLIRContext`, and parser fallback methods.
- The generated assembly-format code for dialect attributes and types depends on these templates.

## Integration Points
- Dialect attr/type implementations include this header to implement custom parser/printer hooks.
- ODS-generated parser code relies on `FieldParser` specializations for parameter parsing.
- Users can specialize `FieldParser` for dialect-specific field types rather than writing full manual parsers.
- `DialectAsmParser::getFullSymbolSpec` supports dialects that need to delegate or reparse the entire custom symbol spelling.

## Risks
- Container parsing matches any type with `push_back`; unintended types can select the generic list parser if they satisfy that trait.
- Optional parsing distinguishes absence from parse failure through `OptionalParseResult`; mishandling this changes syntax acceptance.
- Attribute fallback parsing may require dialect loading, so missing `dialectName` metadata can make generated parsers fail for dialect attributes.
- Custom `FieldParser` specializations must return `FailureOr<T>` consistently or generated parsers will not compose.

## Test/Build Signals
- C++ compilation of generated attribute/type parsers validates `FieldParser` availability for all parameter types.
- Assembly round-trip tests for custom attributes/types exercise parser and printer integration.
- Tests with optional fields, list fields, affine-map fields, and dialect-specific attributes validate the provided specializations.
