# Research: sources/llvm-project/mlir/lib/Tools/tblgen-lsp-server/TableGenServer.cpp

## Purpose
This file implements the TableGen semantic backend for the LSP server. It parses `.td` contents, converts diagnostics, gathers include links, indexes records and fields, and answers definition, references, and hover requests.

## Important APIs/data structures
`TableGenIndexSymbol` represents either a `Record` or `RecordVal`, with definition range and references. `TableGenRecordSymbol` and `TableGenRecordValSymbol` specialize the symbol type. `TableGenIndex` maps source intervals to symbols with an `IntervalMap`. `TableGenTextFile` owns contents, version, include directories, `SourceMgr`, `RecordKeeper`, index, and parsed include links. `TableGenServer::Impl` stores options, compilation database, and URI-keyed open files.

## Control Flow
`TableGenTextFile` initializes include directories from the file directory plus extra dirs, creates a memory buffer, configures source manager/VFS and diagnostic handler, parses with `TableGenParseFile`, gathers includes, and builds the index on successful parse. Definition lookup checks whether a record value's definition has a base value in a superclass and redirects go-to-def for overridden fields. References return definition plus collected reference ranges. Hover handles include links, records, template args, and fields, including summary/description fields and source doc comments. The top-level server adds compilation-database include dirs on document open and reinitializes files on successful incremental updates.

## Dependencies
It depends on MLIR LSP support utilities, compilation databases, source-manager utilities, indented streams, LLVM interval maps, pointer unions, string maps, LSP protocol/logging, path/VFS support, and LLVM TableGen parser/record APIs.

## Integration Points
`LSPServer.cpp` delegates LSP requests here. `TableGenLspServerMain.cpp` supplies extra include directories and compilation database paths. Shared include-hover and document-link support comes from `mlir/Tools/lsp-server-support/SourceMgrUtils.h`.

## Risks
Token range conversion is heuristic, especially for identifier-like and string tokens. Interval-map insertion skips overlapping ranges, so ambiguous or nested source references may select only the first symbol. Diagnostics outside the main file are filtered from the document diagnostics. Incremental update failure erases the file to avoid stale data.

## Test/build signals
Tests should cover parser diagnostics, include document links/hover, go-to-definition for records, references for classes/defs/fields, base-field go-to-def from `let` overrides, template arg hover, and field documentation inherited from base values. Build requires LLVM TableGen and LSP support linkage.
