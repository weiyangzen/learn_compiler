# Research: sources/llvm-project/mlir/lib/Tools/mlir-lsp-server/MLIRServer.h

## Purpose
This header declares `mlir::lsp::MLIRServer`, the semantic MLIR service used by the transport-facing LSP layer.

## Important APIs/data structures
`MLIRServer` exposes document lifecycle APIs (`addOrUpdateDocument`, `removeDocument`), query APIs (`getLocationsOf`, `findReferencesOf`, `findHover`, `findDocumentSymbols`, `getCodeCompletion`, `getCodeActions`), conversion APIs (`convertFromBytecode`, `convertToBytecode`), and workspace configuration (`setWorkspaceRoot`).

The constructor accepts a `DialectRegistryFn`, allowing dialect registry selection per URI. Implementation is hidden behind `std::unique_ptr<Impl>`.

## Control Flow
The header describes a stateful service: clients add/update documents first, then query by URI and position. Conversion from bytecode reads a URI target, while conversion to bytecode uses a tracked text document.

## Dependencies
It depends on local `Protocol.h`, MLIR support aliases, `MlirLspRegistryFunction.h`, LLVM errors, and LLVM LSP protocol types such as `Location`, `Hover`, `Diagnostic`, `CompletionList`, `CodeAction`, `Range`, and `URIForFile`.

## Integration Points
`LSPServer.cpp` is the primary caller. `MlirLspServerMain.cpp` constructs this class from a registry or registry function. Embedders can instantiate it directly to test MLIR language-server behavior without a JSON transport.

## Risks
Because the implementation is opaque, API changes here are the public contract for the MLIR LSP library. Methods generally fail silently with empty results for unknown documents, so callers need document lifecycle discipline.

## Test/build signals
Compilation validates consistency with `MLIRServer.cpp`. Unit or integration tests can drive this interface directly for document updates, query results, diagnostics, and bytecode conversion.
