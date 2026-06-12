# Research: sources/llvm-project/mlir/lib/Tools/mlir-lsp-server/LSPServer.h

## Purpose
This header declares the MLIR LSP server transport entry point.

## Important APIs/data structures
The key API is `llvm::LogicalResult runMlirLSPServer(MLIRServer &server, llvm::lsp::JSONTransport &transport)`. It takes an already configured MLIR semantic server and a JSON transport object.

Forward declarations keep the header small: `MLIRServer`, `llvm::lsp::JSONTransport`, and `llvm::LogicalResult`.

## Control Flow
The header itself has no control flow. Its implementation in `LSPServer.cpp` builds an LSP message handler around the transport and dispatches protocol methods to the given `MLIRServer`.

## Dependencies
The header depends only on `<memory>` and forward declarations. It avoids exposing local protocol internals or MLIR parser details.

## Integration Points
`MlirLspServerMain.cpp` includes this header to start the server loop. Embedders can use it when they want to provide their own transport or preconfigured `MLIRServer`.

## Risks
The function signature is intentionally narrow. Any new required runtime state should generally live in `MLIRServer` or the transport rather than widening this public entry point.

## Test/build signals
Compilation of `MLIRLspServerLib` validates the declaration/definition match. End-to-end LSP tests validate the behavior behind this API.
