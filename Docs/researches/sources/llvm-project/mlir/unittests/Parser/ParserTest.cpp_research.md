# Research: sources/llvm-project/mlir/unittests/Parser/ParserTest.cpp

## Purpose
`ParserTest.cpp` tests MLIR parser APIs for invalid IR handling, end-of-buffer parsing, attribute parsing, and assembly parser source-location tracking.

## Important APIs and Data Structures
`parseSourceString`, `parseAttribute`, `parseSourceFile`, `AsmParserState`, `AsmParser::parseAsm`, `SourceMgr`, `verify`, `OwningOpRef`, and func/LLVM dialect registration.

## Control Flow
Tests create source buffers or strings, register required dialects, parse modules/attributes, and assert success or failure. Location-focused tests parse assembly with parser state enabled and inspect recorded definitions and uses to ensure source ranges are attached as expected.

## Dependencies
Depends on MLIR parser and asm parser libraries, builtin ops, verifier, func and LLVM dialects, LLVM `SourceMgr`, and GoogleMock/GoogleTest.

## Integration Points
The parser APIs are used by command-line tools, tests, language servers, and embedding clients that parse complete modules or smaller attributes.

## Risks
End-of-buffer and invalid-input behavior must fail gracefully. Parser-state tracking must remain synchronized with textual locations or editor tooling and diagnostics become misleading.

## Test and Build Signals
Passing `MLIRParser.Parse*` and `MLIRParser.AsmParserLocations` confirms both parse results and location metadata behavior.
