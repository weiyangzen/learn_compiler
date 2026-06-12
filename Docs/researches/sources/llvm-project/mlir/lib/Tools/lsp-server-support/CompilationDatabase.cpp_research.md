# Research: sources/llvm-project/mlir/lib/Tools/lsp-server-support/CompilationDatabase.cpp

## Purpose
This file implements a small YAML-backed compilation database for MLIR LSP tooling. It maps source files to include directories and provides heuristic defaults for files not explicitly listed.

## Important APIs/data structures
`YamlFileInfo` is the parsed YAML record with `filename` and `includeDirs`. YAML mapping expects required keys `filepath` and `includes`, where `includes` is a semicolon-delimited string.

`CompilationDatabase` loads one or more database files in its constructor. `getFileInfo(StringRef filename)` returns explicit file info or `defaultFileInfo` when the file is unknown. `loadDatabase` parses YAML, inserts entries into `files`, and accumulates include directories into the default info.

## Control Flow
Construction iterates over database paths and calls `loadDatabase`. Empty database paths are ignored. Each non-empty path is opened with `openInputFile`, parsed through `llvm::yaml::Input`, and converted into `YamlFileInfo` records.

When parsing a record, the file path is normalized through `URIForFile::fromFile(...).file()` so future URI-derived file names match database keys. Duplicate file entries are ignored after an info log. Include directories from newly inserted entries are collected in a `SetVector` and appended to the default file info.

## Dependencies
The file depends on MLIR file utilities, LLVM YAML traits, LLVM LSP URI/logging support, `SetVector`, and string splitting helpers.

## Integration Points
Language servers use this data to configure include search behavior for source managers. The default include aggregation improves behavior for project files without direct database entries.

## Risks
The YAML schema is narrow and requires both keys. Include strings use semicolon splitting, so paths containing semicolons are not representable. Duplicate file records silently keep the first entry. The default include heuristic can expose include directories to unrelated files, improving completion but potentially masking missing database coverage.

## Test/build signals
Tests should cover YAML parsing, path normalization, duplicate handling, empty/missing database files, semicolon include splitting, and default include propagation. Build signal comes from `MLIRLspServerSupportLib`.
