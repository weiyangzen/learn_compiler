# Research: sources/llvm-project/mlir/lib/Tools/mlir-lsp-server/MlirLspServerMain.cpp

## Purpose
This file implements the library entry points for running the MLIR LSP server from command-line style arguments.

## Important APIs/data structures
The main APIs are `mlir::MlirLspServerMain(int argc, char **argv, DialectRegistryFn registry_fn)` and the overload accepting a `DialectRegistry &`. Command-line options configure JSON input style, lit-test mode, log level, and pretty JSON output.

The transport type is `llvm::lsp::JSONTransport`, and logging is controlled by `llvm::lsp::Logger`.

## Control Flow
The function declares hidden/testing-oriented command-line options, parses them, expands `-lit-test` into delimited input, verbose logging, and pretty output, then sets the logger level. It switches stdin to binary mode, creates a JSON transport from stdin/stdout, registers `mlir.bytecode-mlir` as an accepted URI scheme, constructs `MLIRServer`, and calls `runMlirLSPServer`.

The registry overload wraps a fixed `DialectRegistry` in a URI-ignoring callback and forwards to the registry-function overload.

## Dependencies
It depends on `MlirLspServerMain.h`, local `LSPServer.h` and `MLIRServer.h`, LLVM command-line parsing, LSP logging/transport, and LLVM program utilities.

## Integration Points
Executable entry points can call these functions after preparing a dialect registry. Lit tests can use `-lit-test` to get deterministic delimited JSON and verbose logs. Bytecode conversion requests rely on the registered custom URI scheme.

## Risks
Command-line options are function-static in practice through LLVM `cl`, so embedding multiple command-line tools in one process can run into option registration constraints. The fixed registry overload returns the same registry for every URI, which is simple but less flexible than `DialectRegistryFn`.

## Test/build signals
Signals include successful `MLIRLspServerLib` build, command-line parsing tests for `-lit-test`, and LSP integration tests using standard and delimited JSON input styles.
