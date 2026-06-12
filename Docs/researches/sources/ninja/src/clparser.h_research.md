# Research: sources/ninja/src/clparser.h

## Purpose

`clparser.h` declares `CLParser`, Ninja's adapter for converting Visual Studio `cl.exe` output into clean compiler output plus discovered include dependencies.

## Important APIs and Data Structures

- Static helpers: `FilterShowIncludes()`, `IsSystemInclude()`, and `FilterInputFilename()`.
- Main API: `Parse(const std::string& output, const std::string& deps_prefix, std::string* filtered_output, std::string* err)`.
- Output state: `std::set<std::string> includes_`, which deduplicates normalized include paths.

## Control Flow

The interface separates testable line-level filters from whole-output parsing. Callers provide the raw compiler output and optional localized dependency prefix, and `Parse()` fills both parser state and filtered text output.

## Dependencies

The header depends only on `set` and `string`. Implementation details for metrics, path normalization, and platform behavior are kept in `clparser.cc`.

## Integration Points

`CLParser` is used by MSVC command handling to convert `/showIncludes` stderr/stdout text into dependency records compatible with Ninja's graph and deps-log handling.

## Risks

The parser object stores includes across a parse call; callers should use a fresh parser or intentionally manage accumulated state. The API requires `output` and `filtered_output` not to alias, enforced by implementation assertion. The include set loses order, which is acceptable for dependency identity but not for output replay.

## Test and Build Signals

Tests in `clparser_test.cc` directly target every public helper and the main parse method. Compile signals include consumers continuing to pass a writable filtered-output string and error string.
