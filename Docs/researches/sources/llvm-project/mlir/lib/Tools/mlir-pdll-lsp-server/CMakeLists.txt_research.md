# Research: sources/llvm-project/mlir/lib/Tools/mlir-pdll-lsp-server/CMakeLists.txt

## Purpose
This CMake file defines the reusable PDLL language-server library.

## Important APIs/data structures
The target is `MLIRPdllLspServerLib`, declared with `llvm_add_library`. It compiles `LSPServer.cpp`, `PDLLServer.cpp`, `Protocol.cpp`, and `MlirPdllLspServerMain.cpp`, and publishes headers under `${MLIR_MAIN_INCLUDE_DIR}/mlir/Tools/mlir-pdll-lsp-server`.

## Control Flow
CMake groups the PDLL LSP transport, semantic server, protocol support, and main entry point into a single library. It links LLVM `SupportLSP` and the MLIR/PDLL libraries required by the implementation.

## Dependencies
Public dependencies are `MLIRPDLLCodeGen`, `MLIRPDLLParser`, and `MLIRLspServerSupportLib`. These provide PDLL parsing, PDLL code-generation metadata, and shared LSP source-manager utilities.

## Integration Points
The PDLL LSP executable or embedders link this target. It shares source-manager/include support with the MLIR LSP server but uses PDLL-specific parser and server implementation files.

## Risks
The file uses `llvm_add_library` rather than `add_mlir_library`, so dependency visibility and install behavior should be checked when changing target structure. CMake dependencies must stay aligned with PDLL server features such as parsing, completion, include handling, and code generation metadata.

## Test/build signals
Build success for `MLIRPdllLspServerLib` and its executable is the basic signal. PDLL LSP tests should cover initialization, parsing diagnostics, completion, include handling, hover, and any protocol-specific requests.
