# Research: sources/llvm-project/mlir/lib/Tools/tblgen-lsp-server/CMakeLists.txt

## Purpose
This CMake file builds `TableGenLspServerLib`, the reusable library for the TableGen language server.

## Important APIs/data structures
It sets LLVM link components to `Demangle`, `Support`, `TableGen`, and `SupportLSP`, then creates `llvm_add_library(TableGenLspServerLib ...)` from `LSPServer.cpp`, `TableGenServer.cpp`, and `TableGenLspServerMain.cpp`. It disables linking against the LLVM dylib and links publicly against `MLIRLspServerSupportLib` and `MLIRSupport`.

## Control Flow
CMake declares the library, identifies public headers under the TableGen LSP tool include path, sets LLVM component dependencies, and adds MLIR support libraries.

## Dependencies
The target depends on LLVM TableGen parser/record infrastructure, LSP support, general LLVM support, MLIR shared LSP server support, and MLIR support utilities.

## Integration Points
This library packages the transport layer, semantic server, and main routine together for a TableGen LSP binary.

## Risks
The target disables LLVM dylib linkage, which is likely tied to TableGen/static component constraints. Dependency drift in `TableGenServer.cpp` or `LSPServer.cpp` must be reflected here.

## Test/build signals
Successful linkage of `TableGenLspServerLib` is the main build signal. LSP protocol tests exercise the combined target through the main routine.
