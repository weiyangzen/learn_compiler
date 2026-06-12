# Research: sources/ninja/src/manifest_parser_test.cc

## Purpose
Comprehensive unit tests for manifest parsing semantics, diagnostics, graph construction, and edge metadata.

## Important APIs/Data Structures
- `ParserTest` fixture owns `State` and `VirtualFileSystem`.
- `AssertParse` uses `ManifestParser::ParseTest` and `VerifyGraph`.
- Tests inspect `Rule`, `Edge`, `Node`, bindings, defaults, and dyndep fields.

## Control Flow
Tests feed inline manifest fragments or virtual include files, parse them, then assert graph shape, command evaluation, node canonicalization, scoping, rule attributes, defaults, implicit/order-only deps, validations, implicit outputs, dyndep handling, and exact errors.

## Dependencies
Depends on `manifest_parser.h`, `graph.h`, `state.h`, and `test.h`. It indirectly exercises lexer and eval-string behavior.

## Integration Points
This is the main regression suite for `manifest_parser.cc` and protects behavior relied on by `ninja.cc` manifest loading and command-line tools.

## Risks
Exact diagnostic assertions make parser error changes high-friction. Platform-specific canonicalization branches mean full coverage requires Windows and non-Windows runs.

## Test/Build Signals
Passing all `ParserTest` cases demonstrates manifest syntax compatibility across empty input, rules, variables, includes, subninjas, errors, pools, defaults, CRLF, UTF-8, and dyndep validation.
