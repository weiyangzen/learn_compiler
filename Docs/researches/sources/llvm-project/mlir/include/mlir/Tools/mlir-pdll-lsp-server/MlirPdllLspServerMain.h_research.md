# Research: sources/llvm-project/mlir/include/mlir/Tools/mlir-pdll-lsp-server/MlirPdllLspServerMain.h

## Purpose

`MlirPdllLspServerMain.h` declares the standalone entry point for the PDLL language server.

## Important APIs and Data Structures

- `MlirPdllLspServerMain(int argc, char **argv)` returns `llvm::LogicalResult`.
- The header forward-declares only the LLVM result type.

## Control Flow

A PDLL LSP binary forwards `argc`/`argv` to this function. The implementation initializes server options, starts the LSP transport, parses PDLL files, and provides diagnostics/completion through PDLL parser support.

## Dependencies

The header has minimal dependencies: forward declaration of `llvm::LogicalResult` and the MLIR namespace.

## Integration Points

It connects the PDLL parser, code-completion hooks, source-manager utilities, and any compilation database/include handling used by the PDLL LSP implementation.

## Risks

The API does not accept explicit registry/context parameters, so customization is controlled by command-line or implementation internals. Failures are reduced to `LogicalResult`, so callers need implementation diagnostics for details.

## Test and Build Signals

Signals include standalone server build, LSP initialization tests, PDLL diagnostics tests, completion/signature-help tests, and include-resolution tests for PDLL files.
