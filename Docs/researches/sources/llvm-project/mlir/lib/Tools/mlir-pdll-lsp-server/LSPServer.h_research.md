# Research: sources/llvm-project/mlir/lib/Tools/mlir-pdll-lsp-server/LSPServer.h

## Purpose
This header declares the public entry point for running the PDLL language server loop. It keeps the transport-facing implementation private while exposing the single function needed by the tool main.

## Important APIs/data structures
The key API is `llvm::LogicalResult runPdllLSPServer(PDLLServer &server, llvm::lsp::JSONTransport &transport)`. The header forward-declares `PDLLServer` and `JSONTransport`, avoiding heavy includes and keeping consumers independent of the full LSP implementation.

## Control Flow
There is no runtime control flow in the header. Its role is compile-time declaration: callers construct a `PDLLServer`, construct a `JSONTransport`, then pass both to `runPdllLSPServer`.

## Dependencies
It depends only on `<memory>` and forward declarations in the `llvm` and `mlir::lsp` namespaces. The concrete dependencies live in `LSPServer.cpp`.

## Integration Points
`MlirPdllLspServerMain.cpp` includes this header to start the language server after parsing command-line options. Other code should interact with PDLL language functionality through `PDLLServer.h`, while this header is specifically for running the LSP loop.

## Risks
The header intentionally hides implementation details, so ABI/API changes are concentrated in this single function signature. The include guard name uses the local tool path and must remain unique across MLIR tool headers.

## Test/build signals
Successful compilation of the PDLL LSP main is the primary build signal. Link errors would indicate mismatch between this declaration and the definition in `LSPServer.cpp`.
