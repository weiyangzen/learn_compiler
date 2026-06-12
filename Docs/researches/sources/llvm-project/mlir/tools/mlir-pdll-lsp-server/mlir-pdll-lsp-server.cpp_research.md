# Research: sources/llvm-project/mlir/tools/mlir-pdll-lsp-server/mlir-pdll-lsp-server.cpp

## Purpose
This file is the executable entry point for the PDLL language server.

## Important APIs/data structures
- `MlirPdllLspServerMain` is the delegated server main.
- `failed(...)` converts `LogicalResult` to process status semantics.

## Control flow
`main` simply calls `MlirPdllLspServerMain(argc, argv)` and returns whether it failed.

## Dependencies
It depends on MLIR support utilities and the PDLL LSP server main header.

## Integration points
This file is the command-line wrapper for `MLIRPdllLspServerLib`.

## Risks
All meaningful behavior resides in the library; this wrapper can only fail by incorrect argument forwarding or link issues.

## Test/build signals
Successful startup and shutdown are determined by `MlirPdllLspServerMain`'s return value.
