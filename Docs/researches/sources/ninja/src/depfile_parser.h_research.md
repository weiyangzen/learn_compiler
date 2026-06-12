# Research: sources/ninja/src/depfile_parser.h

## Purpose

`depfile_parser.h` declares the parser for dependency files emitted by compiler `-M` modes.

## Important APIs and Data Structures

- `DepfileParserOptions` is currently an empty options struct reserved for parser configuration.
- `DepfileParser` exposes a constructor and `Parse(std::string* content, std::string* err)`.
- Parsed outputs and inputs are stored as `std::vector<StringPiece> outs_` and `ins_`.
- The parser stores its `options_` value.

## Control Flow

The header documents the central API contract: input must be NUL-terminated, parsing may mutate the string in place, and returned `StringPiece` values point into the same string. Consumers call `Parse()` once per depfile content buffer and then read `outs_` and `ins_`.

## Dependencies

The header includes `string`, `vector`, and `string_piece.h`. The generated implementation lives in `depfile_parser.cc`, with `depfile_parser.in.cc` as the re2c source.

## Integration Points

The parser interface is consumed by build execution code when loading depfiles, by tests, and by the depfile perftest. Its output shape feeds graph dependency discovery and deps-log recording.

## Risks

The most important lifetime risk is that `outs_` and `ins_` do not own their strings. Any caller that destroys or modifies `content` after parsing invalidates the pieces. Empty options make future option additions ABI/API-sensitive for call sites using default construction.

## Test and Build Signals

Compilation of all depfile consumers checks the API shape. Runtime signals come from `depfile_parser_test.cc`, `build_test.cc` depfile cases, and `depfile_parser_perftest.cc`.
