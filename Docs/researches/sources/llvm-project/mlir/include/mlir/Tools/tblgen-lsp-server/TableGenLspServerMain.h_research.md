# Research: sources/llvm-project/mlir/include/mlir/Tools/tblgen-lsp-server/TableGenLspServerMain.h

## Purpose

`TableGenLspServerMain.h` declares the standalone entry point for the TableGen language server.

## Important APIs and Data Structures

- `TableGenLspServerMain(int argc, char **argv)` returns `llvm::LogicalResult`.
- The header forward-declares only `LogicalResult`.

## Control Flow

A `tblgen-lsp-server` binary forwards command-line arguments to this function. The implementation initializes the LSP transport, parses TableGen files, tracks includes, and serves diagnostics and language features.

## Dependencies

The header has minimal dependencies: LLVM result forward declaration and MLIR namespace.

## Integration Points

It can share LSP support utilities such as compilation database handling and source-manager range/include helpers. It is the public embedding point for TableGen LSP binaries.

## Risks

Customization is not exposed in the signature, so behavior depends on implementation and CLI options. Include path and source-manager setup are critical for useful diagnostics.

## Test and Build Signals

Signals include standalone server build, LSP initialization tests, TableGen diagnostics, include navigation, hover/completion behavior, and failure propagation through `LogicalResult`.
