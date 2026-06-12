# Research: sources/ninja/src/depfile_parser_test.cc

## Purpose

`depfile_parser_test.cc` is the focused unit-test suite for `DepfileParser`.

## Important APIs and Data Structures

- Fixture: `DepfileParserTest`, containing `DepfileParser parser_` and a persistent `input_` string so returned `StringPiece` values remain valid.
- Helper: `Parse(const char* input, string* err)` assigns `input_` and invokes `parser_.Parse()`.
- Assertions inspect `parser_.outs_`, `parser_.ins_`, and parse error strings.

## Control Flow

Tests feed inline depfile snippets into the parser and verify output/input vectors. The suite starts with basic rules and continuations, then covers Windows drive paths, special filename characters, spaces, backslashes, escaped hash and colon handling, duplicate and multiple outputs, multiple rules with LF and CRLF, indented rules, `-MP` compatibility, empty files, and malformed missing-colon or buggy `-MP` cases.

## Dependencies

The file includes `depfile_parser.h` and `test.h`. It depends on `StringPiece::AsString()` for assertions and on the test framework fixture lifecycle.

## Integration Points

These tests lock down the parser behavior used by build execution and deps-log recording. They are the main safety net for edits to `depfile_parser.in.cc` and regenerated `depfile_parser.cc`.

## Risks

The fixture reuses a single parser per test, so each test assumes a fresh fixture instance. The suite uses inline cases rather than full compiler-generated depfiles, so large-file performance and unusual toolchain formats require complementary perftest or integration coverage.

## Test and Build Signals

Passing all cases signals correct handling of common compiler depfile syntax and several historical edge cases. Failure messages on `BuggyMP` and `MissingColon` are explicit API behavior and should not change casually.
