# Research: sources/llvm-project/mlir/lib/Tools/tblgen-lsp-server/LSPServer.h

## Purpose
This header declares the public entry point for running the TableGen LSP server loop.

## Important APIs/data structures
The key API is `llvm::LogicalResult runTableGenLSPServer(TableGenServer &server, llvm::lsp::JSONTransport &transport)`. It forward-declares `TableGenServer` and `JSONTransport`.

## Control Flow
The header only declares the call boundary. Callers configure a `TableGenServer` and transport, then pass them to the implementation in `LSPServer.cpp`.

## Dependencies
It uses lightweight forward declarations and `<memory>`, avoiding direct inclusion of TableGen parser or LSP protocol implementation details.

## Integration Points
`TableGenLspServerMain.cpp` includes this header to start serving after command-line parsing. The semantic methods are declared separately in `TableGenServer.h`.

## Risks
Any change in the run-loop signature must be synchronized with `LSPServer.cpp` and the main routine. The header is intentionally narrow, so adding transport-facing features should usually not expand this API.

## Test/build signals
Compilation of the TableGen LSP library verifies this declaration. Link errors would indicate a mismatch with the implementation.
