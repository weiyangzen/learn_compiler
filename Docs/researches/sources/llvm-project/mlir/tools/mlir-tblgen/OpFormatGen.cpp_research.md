# Research: sources/llvm-project/mlir/tools/mlir-tblgen/OpFormatGen.cpp

## Purpose
`OpFormatGen.cpp` generates C++ `parse` and `print` methods for MLIR operations from ODS declarative assembly formats. It converts an operation's TableGen `assemblyFormat` string into an internal format-element tree, verifies that the format is complete and unambiguous, and emits parser/printer code into an `OpClass`.

The file is also responsible for newer operation property integration in declarative formats. When properties are enabled, parsed inherent attributes may be stored in the generated operation `Properties` struct instead of directly in `OperationState::attributes`, and `prop-dict` can parse or print property dictionaries.

## Important APIs and Data Structures
- `mlir::tblgen::generateOpFormat(const Operator &, OpClass &, bool hasProperties)`: public entry point declared in `OpFormatGen.h`.
- `OpVariableElement<VarT, Kind>`: local template for variables referring to ODS operands, results, attributes, properties, regions, and successors.
- `AttributeVariable`, `OperandVariable`, `ResultVariable`, `RegionVariable`, `SuccessorVariable`, `PropertyVariable`: typed wrappers over operation components used by parser/printer generation.
- `AttributeLikeVariable`: common RTTI shim for attributes and properties, mainly for unit-like optional anchors and `oilist` clauses.
- Directive classes: `AttrDictDirective`, `PropDictDirective`, `FunctionalTypeDirective`, `TypeDirective`, `OIListElement`, plus aliases for `operands`, `results`, `regions`, and `successors`.
- `OperationFormat`: central generation state. It stores parsed `elements`, type-resolution state for operands/results, buildable type builders, used attributes/properties, and flags such as `allOperands`, `allOperandTypes`, `allResultTypes`, `infersResultTypes`, `hasImplicitTermTrait`, and `hasPropDict`.
- `OperationFormat::TypeResolution`: records how a type is resolved, either by a buildable type, another operand/result, an attribute type, or a transformed resolver.
- `OpFormatParser`: `FormatParser` subclass that maps tokens and directives to operation-specific elements and verifies the whole declarative format.

## Control Flow
The public control flow starts in `generateOpFormat`. If the operation has no assembly format, the file still emits `setPropertiesFromParsedAttr` when needed for custom assembly implementations and returns. Otherwise it creates an LLVM `SourceMgr` over `op.getAssemblyFormat()`, constructs `OperationFormat` and `OpFormatParser`, parses the format, then calls `OperationFormat::genParser` and `OperationFormat::genPrinter`.

Parsing first builds local format elements through `OpFormatParser::parseVariableImpl` and `parseDirectiveImpl`. Variables are resolved against the `Operator`'s attributes, properties, operands, results, regions, and successors; directives such as `attr-dict`, `prop-dict`, `type`, `functional-type`, `operands`, `regions`, `successors`, and `oilist` create directive elements and update seen-state.

Verification happens in `OpFormatParser::verify`. It requires an `attr-dict`, collects type inference opportunities from traits including `AllTypesMatch`, `SameTypeOperands`, `SameOperandsAndResultType`, `TypesMatchWith`, `ShapedTypeMatchesElementCountAndTypes`, and `InferTypeOpInterface`, and then verifies attributes, results, operands, regions, successors, and `oilist` rules. It also records `fmt.usedAttributes`, `fmt.usedProperties`, and `fmt.hasPropDict`.

Parser emission starts with storage declarations from `genElementParserStorage`, emits parser code for each element via `genElementParser`, then resolves regions, successors, variadic segment sizes, operand/result types, and optional result type inference. Attribute/property parsing has special paths for enum attributes, symbol name attributes, buildable typed attributes, unit attributes/properties, and optional/default-valued elements. Property support routes assignments through `result.getOrAddProperties<Op::Properties>()`.

Printer emission walks the same element tree in `genElementPrinter`. It manages spacing and punctuation, elides unit anchors in optional groups, prints order-independent optional list clauses only when their variables are present/non-default, and emits specialized output for attributes, properties, operands, regions, successors, type directives, functional types, dictionaries, and custom directives.

## Dependencies
- Local generator headers: `OpFormatGen.h`, `FormatGen.h`, `OpClass.h`.
- MLIR TableGen APIs: `mlir/TableGen/Class.h`, `EnumInfo.h`, `Format.h`, `Operator.h`, and `Trait.h`.
- MLIR/LLVM support types: `FmtContext`, `MethodBody`, `FormatElement`, `FormatParser`, `OpClass`, `Operator`, `NamedAttribute`, `NamedTypeConstraint`, `NamedProperty`, `NamedRegion`, `NamedSuccessor`, `LogicalResult`, `FailureOr`, `SMLoc`.
- LLVM containers and utilities: `MapVector`, `SmallBitVector`, `SmallSetVector`, `StringSet`, `TypeSwitch`, `formatv`, `SourceMgr`, `Signals`.

## Integration Points
- Called by the operation C++ class generator to add `parse` and `print` methods to each generated `OpClass`.
- Consumes ODS `Operator` metadata and trait records from TableGen; generated code targets MLIR's `OpAsmParser`, `OpAsmPrinter`, `OperationState`, region/successor APIs, and op property APIs.
- Relies on the shared `FormatGen` parser model for generic format tokens, optional groups, custom directives, refs, whitespace, literals, and qualified markers.
- Emits `setPropertiesFromParsedAttr` for property dictionary conversion, allowing generated or custom assembly parsers to share property population logic.

## Risks
- Declarative format ambiguity is a major concern. The file explicitly rejects risky patterns such as untyped generic attribute parsing followed by `:` and `attr-dict` directly followed by regions.
- Operand/result type resolution is sensitive to traits. Missing, incorrect, or newly introduced traits can make a format fail verification or generate incorrect resolver code.
- Variadic and optional operands/results depend on segment-size traits or inference. Unsupported combinations produce fatal errors or invalid accessors in generated code.
- Property support overlaps with inherent attributes and `prop-dict`; mistakes can silently route values to the wrong storage or fail dictionary conversion.
- Custom directives are trusted C++ hook points. The generator only checks parameter shape, not semantic compatibility of user-provided parser/printer bodies.
- The file uses process exit when `formatErrorIsFatal` is true, so malformed TableGen input can terminate generation after running interrupt cleanup handlers.

## Test/Build Signals
- Build signal: compile `mlir-tblgen` and generators that include operation definition generation, because this file injects generated C++ methods into op classes.
- TableGen signal: run `mlir-tblgen` on dialects with declarative assembly formats, especially formats using optional groups, `oilist`, `attr-dict-with-keyword`, `prop-dict`, custom directives, variadic-of-variadic operands, and inferred result types.
- Runtime signal: MLIR parser/printer round-trip tests for affected dialect ops validate the generated parser/printer behavior.
- Negative tests should cover malformed declarative formats: missing `attr-dict`, duplicate directives, unbound `ref`, ambiguous `:` after attributes, missing operand/result type resolution, and invalid optional-group or `oilist` anchors.
