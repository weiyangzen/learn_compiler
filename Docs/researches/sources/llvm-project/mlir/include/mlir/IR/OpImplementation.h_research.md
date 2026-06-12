# Research: sources/llvm-project/mlir/include/mlir/IR/OpImplementation.h

## Purpose

`OpImplementation.h` declares the assembly parser/printer APIs used by MLIR dialects and operations to implement custom textual syntax. It provides generic `AsmPrinter` and `AsmParser` bases, operation-specific `OpAsmPrinter` and `OpAsmParser` interfaces, dialect resource handles, helpers for custom attribute/type parsing and printing, and includes generated OpAsm interfaces.

## Important APIs/Data Structures

- `AsmDialectResourceHandle` is a type-erased handle to a dialect-owned assembly resource, storing an opaque resource pointer, a resource `TypeID`, and the owning dialect.
- `AsmDialectResourceHandleBase<DerivedT, ResourceT, DialectT>` is a CRTP base that type-checks and casts resource handles for concrete resource types.
- `AsmPrinter` exposes stream access, indentation, stabilized floating point printing, integer printing, type/attribute printing, alias printing, string/symbol/resource printing, type-list printing, dimension-list printing, and cyclic mutable attribute/type print guards.
- Overloaded `operator<<` functions let printer implementations stream `Type`, `Attribute`, `APFloat`, bools, type ranges, arrays, and ordinary streamable values. Base `AsmPrinter` intentionally deletes direct `ValueRange` streaming to avoid confusing values with types.
- `OpAsmPrinter` adds operation-specific printing: operands, successors, successor use lists, attribute dictionaries, custom-or-generic ops, generic ops, regions, shadowed region arguments, affine maps/expressions over SSA ids, functional operation types, locations, and block arguments.
- `AsmParser` exposes token parsing, diagnostics, source locations, builder access, comma-separated list parsing, keyword switching, attribute parsing, type parsing, affine/integer-set parsing, symbol parsing, resource handle parsing, cyclic parse guards, and code completion hooks.
- `AsmParser::Delimiter` enumerates supported list delimiters, including required and optional parens, square brackets, angle brackets, and braces.
- `AsmParser::KeywordSwitch` provides a StringSwitch-like parse helper with code-completion support for expected keywords.
- `OpAsmParser` adds operation-specific parsing. Its `UnresolvedOperand` records SSA token location, name, and result number before type resolution; `Argument` records region/block argument name, type, attributes, and optional source location.
- `OpAsmParser` APIs parse generic operations, custom operation names, generic operation suffixes, operands, operand lists, trailing operands, resolved operands, affine expressions/maps with SSA ids, block arguments, regions, successors, successor use lists, and assignment lists.
- Custom assembly helpers `printDimensionList` and `parseDimensionList` support TableGen `custom<DimensionList>(...)`.
- The header includes generated `OpAsmOpInterface.h.inc` and `OpAsmDialectInterface.h.inc`.
- LLVM `DenseMapInfo<AsmDialectResourceHandle>` enables resource handles as DenseMap keys.

## Control Flow

Custom printing starts with an operation's print hook receiving an `OpAsmPrinter`. The implementation writes through `getStream` or printer helpers, usually printing operands, attributes, regions, successors, and functional types in a dialect-specific order. When custom syntax is unavailable or inappropriate, `printCustomOrGenericOp` and `printGenericOp` provide fallback paths. Attribute and type printing may use aliases, stripped custom forms, generic prefixed forms, or cyclic-print guards for mutable recursive objects.

Custom parsing starts with an `OpAsmParser` after the operation introducer has already consumed the result list and operation name. The parser reads operands as `UnresolvedOperand` values, parses attributes/types/regions/successors with high-level helpers, and then resolves SSA operands against expected types into `Value` lists. Operation parsers fill an `OperationState`, including operands, result types, regions, successors, attributes, and properties.

Optional parse APIs distinguish absent syntax from malformed present syntax with `OptionalParseResult`. Required parse helpers commonly capture the current location, call an optional parser, and emit a diagnostic if no value was present.

Custom attribute/type fallback parsing first allows dialect-specific stripped syntax, but invokes the generic parser if the next token signals generic syntax. Template wrappers then validate the resulting concrete attribute or type class and append named attributes when requested.

Resource parsing loads the owning dialect, parses a type-erased resource handle for that dialect, then checks that it matches the requested concrete resource handle type.

## Dependencies

This header includes `BuiltinTypes.h`, `DialectInterface.h`, `OpAsmSupport.h`, `OpDefinition.h`, LLVM `Twine`, LLVM `SMLoc`, and `<optional>`. It depends on many MLIR IR concepts: `Operation`, `OperationState`, `Region`, `Block`, `Value`, `Type`, `Attribute`, `NamedAttrList`, `DictionaryAttr`, `FunctionType`, `AffineMap`, `AffineExpr`, `IntegerSet`, `Location`, `Builder`, `Dialect`, and `MLIRContext`.

Several methods are pure virtual or declared for out-of-line implementation by the assembly parser/printer implementation. The included generated `.inc` files provide operation and dialect assembly interfaces.

## Integration Points

- `OpDefinition.h` uses `OpAsmParser` and `OpAsmPrinter` in operation parse, print, and property hooks.
- `Operation.h` printing ultimately routes through assembly printers and operation registration hooks.
- Dialect attribute and type classes integrate by defining static `parse(AsmParser &, ...)` and member `print(AsmPrinter &)` methods, detected with SFINAE.
- Dialects can expose assembly resources through `AsmDialectResourceHandle` subclasses and the dialect assembly interface.
- ODS custom assembly formats map to these methods, including operand/result parsing, attr dictionaries, properties, regions, successor lists, and custom directives such as dimension lists.
- Code completion support integrates with keyword parsing through `parseKeywordOrCompletion` and `codeCompleteExpectedTokens`.

## Risks

- Parser APIs intentionally constrain syntax, but dialect custom parsers can still create ambiguous grammar if optional delimiters or keyword parsing are misused.
- Operand parsing and resolution are split. Forgetting to call `resolveOperand(s)` leaves only token references and will not populate operation operands.
- `resolveOperands` checks operand/type list sizes and emits diagnostics at the supplied location or operation name; incorrect type list construction can make otherwise valid syntax fail late.
- `AsmDialectResourceHandle` equality and hashing use only the resource pointer, so handles for different resource IDs with the same pointer would collide semantically.
- Resource handles assume pointed-to resources outlive the handle.
- Cyclic parse/print guards require balanced RAII reset destruction; moving reset objects is supported, but manual virtual push/pop implementations must preserve stack order.
- SFINAE fallback for custom attribute/type parsing depends on exact `parse` and `print` method signatures.
- Base `AsmPrinter` does not print values; custom operation printers must use `OpAsmPrinter` for SSA values and value ranges.

## Test/Build Signals

- Parser/printer build coverage should include dialects with custom operation syntax, custom attributes, custom types, resources, and generated OpAsm interfaces.
- Round-trip tests should parse and print operations with operands, result numbers, regions, successors, attr dictionaries, properties, affine maps/expressions over SSA ids, symbol names, block argument locations, and dimension lists.
- Negative parser tests should cover malformed optional syntax, operand/type count mismatches, wrong concrete attribute/type classes, unknown resource dialects, resource type mismatches, and missing required delimiters.
- Printing tests should cover aliases, stripped attribute/type syntax, generic fallback, debug location specifiers, cyclic mutable attributes/types, and `ValueRange` printing through `OpAsmPrinter`.
