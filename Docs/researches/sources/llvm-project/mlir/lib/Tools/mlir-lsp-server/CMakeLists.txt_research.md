# Research: sources/llvm-project/mlir/lib/Tools/mlir-lsp-server/CMakeLists.txt

## Purpose
This CMake file defines the reusable MLIR language-server library.

## Important APIs/data structures
The target is `MLIRLspServerLib`. It compiles `LSPServer.cpp`, `MLIRServer.cpp`, `MlirLspServerMain.cpp`, and `Protocol.cpp`, and publishes headers under `${MLIR_MAIN_INCLUDE_DIR}/mlir/Tools/mlir-lsp-server`.

## Control Flow
CMake declares the library, adds LLVM `SupportLSP`, and links the MLIR libraries needed for parsing, bytecode writing, IR modeling, function interfaces, and common LSP support.

## Dependencies
Public link dependencies are `MLIRBytecodeWriter`, `MLIRFunctionInterfaces`, `MLIRIR`, `MLIRLspServerSupportLib`, and `MLIRParser`. These align with the implementation’s features: parse MLIR text/bytecode, analyze operations and symbols, complete dialect/operation names, and convert bytecode.

## Integration Points
The target is consumed by the `mlir-lsp-server` executable and any embedding tool that wants to run `MlirLspServerMain` or directly call `runMlirLSPServer`.

## Risks
The library straddles LSP protocol handling and MLIR parsing/IR internals. Adding features can pull in new dialect or interface dependencies, so CMake must track implementation includes carefully to avoid missing or over-broad links.

## Test/build signals
Build success of `MLIRLspServerLib` and the `mlir-lsp-server` executable is the direct signal. LSP lit tests should exercise initialization, diagnostics, completions, hover, document symbols, references, and bytecode conversion.
