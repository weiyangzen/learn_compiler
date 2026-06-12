# Research: sources/llvm-project/mlir/tools/mlir-lsp-server/mlir-lsp-server.cpp

## Purpose
This file is the executable entry point for the MLIR language server. It builds a dialect registry, optionally augments it with test dialects, and delegates server startup to `MlirLspServerMain`.

## Important APIs/data structures
- `DialectRegistry` holds registered dialects and extensions.
- `registerAllDialects` and `registerAllExtensions` populate production registrations.
- Test-only hooks register `TestDialect`, `TestTransformDialectExtension`, and `TestDynDialect`.
- `registryFn` maps an LSP URI to either the full registry or an empty registry for a specific test URI pattern.

## Control flow
`main` initializes a full registry and an empty registry. In test builds, it registers test dialects/extensions. It then constructs a lambda used by the LSP server to select the registry for a file URI, returning the empty registry when the URI contains `-disable-lsp-registration` in test mode. Finally it calls `MlirLspServerMain`.

## Dependencies
It depends on MLIR IR registry headers, all-dialect/all-extension initializers, the MLIR LSP server main API, and LLVM LSP URI support. Test declarations are provided by test libraries when enabled.

## Integration points
This is the boundary between the command-line executable and `MLIRLspServerLib`. The URI-sensitive registry hook supports tests that verify behavior with and without dialect registration.

## Risks
The test-only URI check is intentionally string-based and should not leak into production behavior. Failing to register extensions alongside dialects can degrade LSP parsing and diagnostics for dialect features.

## Test/build signals
The runtime signal is `MlirLspServerMain` returning success or failure. In test builds, files with `-disable-lsp-registration` in the URI should observe an empty registry.
