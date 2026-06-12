# Research: sources/llvm-project/mlir/lib/Tools/mlir-pdll-lsp-server/PDLLServer.h

## Purpose
This header defines the semantic service API used by the PDLL LSP transport layer. It separates editor protocol plumbing from PDLL parsing, indexing, diagnostics, navigation, hover, completion, signature help, inlay hints, and output generation.

## Important APIs/data structures
`PDLLServer::Options` holds compilation database filenames and extra include directories by reference. `PDLLServer` uses a private `Impl` behind `std::unique_ptr`, providing document lifecycle methods (`addDocument`, `updateDocument`, `removeDocument`) and query methods for locations, references, links, hover, symbols, completion, signature help, inlay hints, and `getPDLLViewOutput`. The header aliases LLVM LSP protocol types into `mlir::lsp`.

## Control Flow
The header describes a stateful service model: documents are added or updated with contents and version numbers, diagnostics are populated through output vectors, and later queries are resolved against the server's stored document map. `removeDocument` returns the last version so the caller can clear diagnostics.

## Dependencies
It depends on `mlir/Support/LLVM.h`, LLVM string utilities, and LLVM LSP protocol declarations. The implementation depends on PDLL AST/ODS/parser/codegen APIs, source-manager utilities, and compilation databases.

## Integration Points
`LSPServer.cpp` calls every public method in this header. `MlirPdllLspServerMain.cpp` constructs the options. Custom protocol support for `PDLLViewOutputKind` and `PDLLViewOutputResult` comes from `Protocol.h`.

## Risks
The `Options` struct stores references, so the referenced vectors must outlive the `PDLLServer`. Query methods silently return empty results for unknown documents, which is appropriate for LSP but can hide lifecycle bugs. All diagnostics are returned by mutation of caller-provided vectors.

## Test/build signals
Compile-time coverage comes from the PDLL LSP library. Unit or protocol tests should open documents before issuing queries and should verify version propagation on close and update.
