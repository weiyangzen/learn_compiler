# Research: sources/llvm-project/mlir/include/mlir/Tools/mlir-lsp-server/MlirLspRegistryFunction.h

## Purpose

`MlirLspRegistryFunction.h` defines the callback type used by MLIR LSP server entry points to obtain a dialect registry for a source URI.

## Important APIs and Data Structures

- `lsp::DialectRegistryFn` is an `llvm::function_ref<DialectRegistry &(const llvm::lsp::URIForFile &uri)>`.
- It forward-declares `DialectRegistry` and LSP `URIForFile`.

## Control Flow

The LSP server can call the function for each opened or parsed URI. The callback returns the dialect registry that should be used for that file, enabling per-file dialect availability.

## Dependencies

The header depends only on forward-declared LLVM `function_ref`, LSP URI type, and MLIR `DialectRegistry`.

## Integration Points

`MlirLspServerMain.h` has an overload accepting this callback. Tool wrappers can provide either one static registry or URI-sensitive registry selection.

## Risks

`function_ref` is non-owning, so the callback object must outlive the server main call. The returned registry is by reference; implementations must ensure it remains valid and is safe for the server's access pattern.

## Test and Build Signals

Signals include LSP server builds with both static and URI-sensitive registry overloads, and integration tests parsing files that require different dialect registrations by URI.
