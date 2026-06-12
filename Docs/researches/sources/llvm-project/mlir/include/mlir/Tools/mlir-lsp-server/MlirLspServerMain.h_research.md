# Research: sources/llvm-project/mlir/include/mlir/Tools/mlir-lsp-server/MlirLspServerMain.h

## Purpose

`MlirLspServerMain.h` declares the standalone entry points for the MLIR language server.

## Important APIs and Data Structures

- `MlirLspServerMain(int argc, char **argv, DialectRegistry &registry)` uses one registry for all parsed IR.
- `MlirLspServerMain(int argc, char **argv, lsp::DialectRegistryFn registry_fn)` allows URI-sensitive registries.
- Both return `llvm::LogicalResult`.

## Control Flow

A binary's `main` function builds or selects dialect registration, then forwards command-line arguments to one of these entry points. The implementation starts the LSP server loop and parses source using the supplied registry source.

## Dependencies

The header includes `MlirLspRegistryFunction.h` and forward-declares LLVM `LogicalResult`.

## Integration Points

Custom MLIR tools can embed or wrap the standard LSP server while controlling dialect availability. It integrates with LSP support utilities and the MLIR parser infrastructure.

## Risks

Registry contents directly determine what source IR can be parsed. A URI callback returning short-lived or mutable registry state can cause parse instability. Command-line parsing failures are reported through `LogicalResult`.

## Test and Build Signals

Signals include standalone `mlir-lsp-server` builds, smoke tests for initialization/shutdown, parse diagnostics with custom dialect registries, and URI-sensitive registry tests.
