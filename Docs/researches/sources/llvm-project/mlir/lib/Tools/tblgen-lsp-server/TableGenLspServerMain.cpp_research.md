# Research: sources/llvm-project/mlir/lib/Tools/tblgen-lsp-server/TableGenLspServerMain.cpp

## Purpose
This file implements the callable main routine for the TableGen LSP server. It parses server options, configures logging and JSON transport, constructs a `TableGenServer`, and starts the LSP run loop.

## Important APIs/data structures
The exported API is `mlir::TableGenLspServerMain(int argc, char **argv)`. Options include `-input-style`, `-lit-test`, `-log`, `-pretty`, `-tablegen-extra-dir`, and `-tablegen-compilation-database`. `TableGenServer::Options` carries compilation database paths and extra include directories.

## Control Flow
After option parsing, `-lit-test` sets delimited input, debug logging, and pretty JSON output. The logger is configured, stdin is switched to binary, a `JSONTransport` is created on stdin/stdout, and `runTableGenLSPServer` is invoked with a configured `TableGenServer`.

## Dependencies
It depends on the local TableGen LSP and server headers, the public main header, LLVM command-line support, LSP logging/transport, and program support.

## Integration Points
This is the binary-facing entry into `TableGenLspServerLib`. Include and compilation database options flow into `TableGenServer`, affecting include resolution and diagnostics.

## Risks
The `-lit-test` shortcut changes multiple independent settings and should be used deliberately. Like other LSP mains, stdout is reserved for protocol output. Options hold vectors that must outlive `TableGenServer`; this function satisfies that by keeping them in scope for the server lifetime.

## Test/build signals
Lit tests can use `-lit-test` with delimited JSON. Build signals include successful linkage against LLVM LSP support and TableGen server code.
