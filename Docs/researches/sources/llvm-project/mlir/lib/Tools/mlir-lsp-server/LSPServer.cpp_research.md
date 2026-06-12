# Research: sources/llvm-project/mlir/lib/Tools/mlir-lsp-server/LSPServer.cpp

## Purpose
This file implements the LSP transport-facing server loop for MLIR. It translates JSON-RPC LSP methods and notifications into calls on `MLIRServer`, then sends replies and diagnostics.

## Important APIs/data structures
The private `LSPServer` struct owns an `MLIRServer &`, an outgoing `textDocument/publishDiagnostics` notification, and a shutdown flag. Its handlers cover initialization, document open/change/close, definition, references, hover, document symbols, completion, code action, and MLIR bytecode conversion.

The exported API is `mlir::lsp::runMlirLSPServer(MLIRServer &, JSONTransport &)`.

## Control Flow
`onInitialize` records the workspace root from `rootUri` or `rootPath`, builds server capabilities, and replies with server info. Document open/change handlers reparse the full document via `addOrUpdateDocument` and publish diagnostics. Close removes the document and clears client diagnostics.

Query handlers call the corresponding `MLIRServer` method and reply with locations, references, hover, symbols, completions, or code actions. Code actions filter by requested kind and currently request quick fixes from diagnostics. Bytecode requests delegate to `convertFromBytecode` or `convertToBytecode`.

`runMlirLSPServer` registers all methods/notifications with `MessageHandler`, creates the diagnostics notification, runs the transport loop, logs transport errors, and returns success only when shutdown was received cleanly.

## Dependencies
The file depends on local `LSPServer.h`, `MLIRServer.h`, `Protocol.h`, and LLVM LSP transport/logging/protocol support.

## Integration Points
`MlirLspServerMain.cpp` constructs the `JSONTransport` and `MLIRServer`, then calls this entry point. The file is the boundary between client protocol behavior and MLIR-specific document analysis.

## Risks
Only full document synchronization is supported for changes. Capability responses need to stay compatible with client expectations. Code action filtering is narrow and only asks the server for quick fixes. Returning failure on transport errors affects executable exit behavior and tests.

## Test/build signals
LSP tests should cover initialize capabilities, full document sync, diagnostics publication/clearing, shutdown behavior, all registered methods, code-action kind filtering, and custom bytecode methods. Build signal comes from `MLIRLspServerLib`.
