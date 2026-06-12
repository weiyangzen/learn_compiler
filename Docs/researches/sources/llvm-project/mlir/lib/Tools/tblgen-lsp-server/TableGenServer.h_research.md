# Research: sources/llvm-project/mlir/lib/Tools/tblgen-lsp-server/TableGenServer.h

## Purpose
This header declares the TableGen semantic service used by the LSP transport layer. It isolates document parsing, indexing, diagnostics, navigation, links, and hover from JSON-RPC handling.

## Important APIs/data structures
`TableGenServer::Options` stores compilation database filenames and extra include directories by reference. `TableGenServer` exposes document lifecycle methods, definition/reference lookup, document-link collection, and hover lookup. A private `Impl` behind `std::unique_ptr` hides the parser and index internals.

## Control Flow
The service model is stateful: callers add or update documents with contents/version and receive diagnostics, then query stored document state by URI and LSP position. `removeDocument` returns the removed version for diagnostic clearing.

## Dependencies
The header depends on MLIR support aliases, LLVM string references, and LLVM LSP protocol types. Concrete TableGen parser and record dependencies are kept in the implementation file.

## Integration Points
`LSPServer.cpp` invokes these methods for each LSP request. `TableGenLspServerMain.cpp` constructs options and the server. The shared compilation database support is used in the implementation.

## Risks
`Options` stores references, so callers must keep option vectors alive for the server lifetime. Unknown-document queries are defined as empty/no-op in the implementation, which is LSP-friendly but can mask lifecycle problems.

## Test/build signals
Compilation verifies the API shape consumed by `LSPServer.cpp`. Protocol tests should cover add/update/remove sequencing before semantic queries.
