# Research: sources/llvm-project/mlir/lib/Tools/tblgen-lsp-server/LSPServer.cpp

## Purpose
This file implements the LSP transport layer for `tblgen-lsp-server`. It advertises TableGen LSP capabilities, forwards protocol requests to `TableGenServer`, publishes diagnostics, and runs the JSON transport loop.

## Important APIs/data structures
The anonymous `LSPServer` struct stores a `TableGenServer`, `JSONTransport`, outgoing diagnostics notification, and shutdown flag. Handlers cover initialize, initialized, shutdown, document open/close/change, definition, references, document links, and hover. `runTableGenLSPServer` registers handlers and starts transport processing.

## Control Flow
Initialization replies with incremental text sync, definition/reference providers, document-link provider, and hover provider. Document notifications update server state and immediately publish diagnostics. Query handlers call the matching `TableGenServer` method and reply with LSP result containers. The run loop logs and consumes transport errors, returning failure on transport error and success according to whether shutdown was requested.

## Dependencies
It depends on `TableGenServer.h`, LLVM LSP protocol, logging, transport, and callbacks. It does not depend directly on TableGen parsing.

## Integration Points
`TableGenLspServerMain.cpp` constructs the server and transport before calling this file's exported function. `TableGenServer.cpp` supplies the semantic implementation behind all query methods.

## Risks
Capability advertisement must match implemented handlers; this file does not advertise completion or symbols. Diagnostics depend on `TableGenServer` converting parser messages accurately. Unexpected transport termination before shutdown yields failure.

## Test/build signals
LSP tests can verify initialize capabilities, diagnostics on open/change, diagnostics clearing on close, and navigation/hover/link responses. Build coverage requires LLVM SupportLSP and MLIR LSP support linkage from CMake.
