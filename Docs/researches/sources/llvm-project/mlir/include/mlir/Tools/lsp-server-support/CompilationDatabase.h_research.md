# Research: sources/llvm-project/mlir/include/mlir/Tools/lsp-server-support/CompilationDatabase.h

## Purpose

`CompilationDatabase.h` declares a small LSP-oriented compilation database for source files, focused on include-directory information.

## Important APIs and Data Structures

- `CompilationDatabase::FileInfo` stores `std::vector<std::string> includeDirs`.
- `CompilationDatabase(ArrayRef<std::string> databases)` loads one or more YAML database files.
- `getFileInfo(StringRef filename)` returns file-specific info or a default entry.
- Internal `files` maps absolute filenames to file info.
- `loadDatabase` is the per-file loader.

## Control Flow

The LSP server constructs the database from configured YAML files. Each database contributes `FileInfo` records keyed by file path. During parsing or include resolution, the server queries the current file path to obtain include directories.

## Dependencies

The header depends on MLIR support aliases, LLVM `StringMap`, and standard memory, strings, and vectors.

## Integration Points

PDLL/TableGen/MLIR LSP servers can use this support layer to map source files to include paths. It pairs with `SourceMgrUtils.h` for source-manager include reporting.

## Risks

Unknown files silently use `defaultFileInfo`; this is convenient but can hide database path errors. The documented YAML shape uses semicolon-delimited includes, so path parsing must handle empty entries and platform path syntax carefully.

## Test and Build Signals

Signals include YAML database loading tests, lookup tests for known and unknown files, include resolution in LSP integration tests, and builds of LSP server support users.
