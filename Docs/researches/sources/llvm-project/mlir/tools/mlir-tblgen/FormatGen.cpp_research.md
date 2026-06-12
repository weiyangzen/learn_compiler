# Research: sources/llvm-project/mlir/tools/mlir-tblgen/FormatGen.cpp

## Purpose
`FormatGen.cpp` implements shared lexing, parsing, verification hooks, and literal/keyword utilities for MLIR custom assembly format generators.

## Important APIs/Data Structures
Implemented types include `FormatToken`, `FormatLexer`, `FormatElement`, and `FormatParser`. Token kinds cover punctuation, keywords, identifiers, literals, variables, and strings. Parser element kinds include literals, strings, variables, whitespace, directives, and optional groups. Utility APIs include `shouldEmitSpaceBefore`, `canFormatStringAsKeyword`, `isValidLiteral`, and the command-line option `formatErrorIsFatal`.

## Control Flow
`FormatLexer::lexToken` skips whitespace, recognizes punctuation, backtick literals, `$` variables, quoted strings, identifiers, and keywords. `FormatParser::parse` repeatedly parses elements until EOF and then delegates final verification to the subclass. Element parsing dispatches to literal, string, variable, directive, and optional-group handlers. Directives route built-ins such as `custom`, `ref`, and `qualified` through shared logic and delegate format-specific directives to subclasses. Optional-group parsing records then/else elements, validates one anchor, verifies child elements, and identifies the first parseable element.

## Dependencies
The implementation depends on `FormatGen.h`, LLVM `StringSwitch`, `SourceMgr`, and TableGen error reporting through `llvm/TableGen/Error.h`.

## Integration Points
This file is the common base used by attr/type and operation assembly format generators. Subclasses provide `parseVariableImpl`, `parseDirectiveImpl`, `verify`, `verifyCustomDirectiveArguments`, `verifyOptionalGroupElements`, and `markQualified`. Enum generation also uses `canFormatStringAsKeyword` to decide whether enum cases can be printed as keywords.

## Risks
Lexing and parsing rules are shared across multiple generated-code surfaces, so changes can alter both attr/type and op format behavior. Optional groups have strict anchor and first-parseable-element rules. String escaping in `parseString` is minimal and intended only for custom directive arguments. `formatErrorIsFatal` defaults to true, making malformed formats hard failures for most invocations.

## Test/Build Signals
Build coverage is from `mlir-tblgen`. Behavioral signals are format parser tests through op and attr/type generator tests, especially invalid literals, variables, `custom`, `ref`, `qualified`, optional groups, spacing behavior, and enum parser/printer keyword validation.
