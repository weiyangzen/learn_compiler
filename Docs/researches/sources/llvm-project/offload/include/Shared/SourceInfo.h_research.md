# Research: sources/llvm-project/offload/include/Shared/SourceInfo.h

## Purpose
This header parses source-location metadata strings produced by Clang/OpenMP lowering for target regions and mapped variables.

## Important APIs and Data Structures
It defines `map_var_info_t`, `ident_t`, `SourceInfo`, and helper `getNameFromMapping`. `SourceInfo` stores the original source string plus parsed name, filename, line, and column.

## Control Flow
Constructors normalize null or simple names into semicolon-delimited metadata, then extract fields with `getSubstring`, strip directory paths with `removePath`, and convert line/column strings with `std::stoi`.

## Dependencies
It depends on C++ strings, fixed-width integers, and OS path separator detection for Windows versus non-Windows.

## Integration Points
Profiling macros, debug messages, mapping diagnostics, and OMPT/source reporting use `SourceInfo` to present readable locations.

## Risks
Parsing assumes semicolon-delimited strings with enough fields. Malformed strings can produce invalid substrings or `std::stoi` exceptions. The method `isAvailible()` contains a spelling error but is part of the local API.

## Test and Build Signals
Mapping debug tests and profiler output with source locations validate this parsing. Tests should include null, simple, and full metadata strings.
