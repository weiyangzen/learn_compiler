# Research: sources/llvm-project/mlir/tools/mlir-tblgen/AttrOrTypeFormatGen.cpp

## Purpose
`AttrOrTypeFormatGen.cpp` generates C++ parser and printer method bodies for custom assembly formats on MLIR attribute and type definitions. It specializes the common `FormatGen` lexer/parser model for `AttrOrTypeDef` parameters, supporting variables, `params`, `struct`, `custom`, `ref`, `qualified`, whitespace, literals, and optional groups.

## Important APIs/Data Structures
The exported entry point is `mlir::tblgen::generateAttrOrTypeFormat(const AttrOrTypeDef &, MethodBody &, MethodBody &)`. Internally, `ParameterElement` wraps an `AttrOrTypeParameter`, tracks optionality, qualified printing, and default-value presence checks. `ParamsDirective` captures all remaining parameters, and `StructDirective` captures named parameter/value pairs. `DefFormat` owns the parsed top-level format elements and emits parser/printer code. `DefFormatParser` derives from `FormatParser` and verifies attr/type-specific rules.

## Control Flow
`generateAttrOrTypeFormat` builds an `llvm::SourceMgr` from `def.getAssemblyFormat()`, parses it through `DefFormatParser`, and then calls `DefFormat::genParser` and `genPrinter`. Parser generation declares `FailureOr<storageType>` temporaries, handles attribute self-type parameters, emits element parsers in format order, asserts mandatory parameters were produced, and finally calls either `getChecked` or `::get`. Printer generation walks the same element tree while tracking spacing state. Directive-specific control flow expands `params` into comma-separated parsing/printing, `struct` into keyed loops with seen flags, `custom` into calls to `parse<Name>`/`print<Name>`, and optional groups into guarded branches.

## Dependencies
This file depends on `AttrOrTypeFormatGen.h`, `FormatGen.h`, `mlir/TableGen/AttrOrTypeDef.h`, `mlir/TableGen/Format.h`, `mlir/TableGen/Class.h` through `MethodBody`, and LLVM support utilities such as `BitVector`, `StringSwitch`, `TypeSwitch`, `SaveAndRestore`, `SourceMgr`, and TableGen diagnostics.

## Integration Points
The generated code is consumed by attr/type definition generation when an ODS attribute or type specifies a custom assembly format. It relies on MLIR parser/printer APIs such as `DialectAsmParser`, `DialectAsmPrinter`, `FieldParser`, `parseKeyword`, `parseOptionalComma`, and `printStrippedAttrOrType`. It also interacts with dialect loading for parameter definitions that name dialect-specific entities.

## Risks
The generator is sensitive to symmetry between generated parse and print paths, especially for optional parameters, default values, `custom` directives, and array-like parameters inside `struct`. The `struct` handling has special bracket insertion for undelimited `ArrayRefParameter` values to avoid comma ambiguity. Optional-group parser generation is complex and easy to regress because the first parseable element controls branch selection. Format verification intentionally rejects duplicate bindings, missing mandatory parameters, direct self-type references, and ambiguous `struct` followed by comma cases.

## Test/Build Signals
Build coverage comes from `mlir-tblgen` compiling this file via `CMakeLists.txt`. Functional signals are TableGen invocations that emit attr/type defs using custom assembly formats, especially tests covering `params`, `struct`, `custom`, `qualified`, optional groups, defaults, self-type attributes, and parser/printer round trips. Format parse failures are fatal by default through the shared `formatErrorIsFatal` option.
