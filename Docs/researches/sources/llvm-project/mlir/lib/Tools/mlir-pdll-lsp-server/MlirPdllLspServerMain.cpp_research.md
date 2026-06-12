# Research: sources/llvm-project/mlir/lib/Tools/mlir-pdll-lsp-server/MlirPdllLspServerMain.cpp

## Purpose
This file implements the callable main routine for the PDLL LSP server. It parses command-line options, configures logging and JSON transport, constructs the semantic `PDLLServer`, and starts the LSP loop.

## Important APIs/data structures
The exported API is `mlir::MlirPdllLspServerMain(int argc, char **argv)`. Command-line options include `-input-style`, `-lit-test`, `-log`, `-pretty`, `-pdll-extra-dir`, and `-pdll-compilation-database`. `PDLLServer::Options` carries compilation database paths and extra include directories.

## Control Flow
The function declares options, parses them with LLVM command-line support, expands `-lit-test` into delimited JSON, verbose logging, and pretty output, then sets the `Logger` level. It switches stdin to binary mode, creates a `JSONTransport` over stdin/stdout, constructs `PDLLServer` from the parsed options, and returns `runPdllLSPServer(server, transport)`.

## Dependencies
It depends on the local LSP and PDLL server headers, the public MLIR main header, LLVM command-line support, LSP logging/transport, and program support for stdin mode changes.

## Integration Points
This function is the bridge from a binary entry point to the reusable PDLL LSP library code. The include-directory and compilation-database options feed into `PDLLServer`, which uses them when opening documents and resolving includes.

## Risks
The `-lit-test` shortcut mutates multiple options after parsing, so tests relying on exact stream style or formatting should account for that. Extra include directories use `llvm::cl::Prefix`, allowing prefixed forms that must match user expectations. The transport writes to `llvm::outs()`, so callers must avoid mixing unrelated stdout output.

## Test/build signals
Build failures would usually indicate mismatched LSP support APIs or option enum changes. Lit tests can exercise `-lit-test`, delimited input, logging levels, include lookup, and compilation database option propagation.
