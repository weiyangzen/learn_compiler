# Research: sources/llvm-project/mlir/lib/Tools/lsp-server-support/CMakeLists.txt

## Purpose
This CMake file defines the shared support library used by MLIR-family language servers.

## Important APIs/data structures
The build target is `MLIRLspServerSupportLib`. It compiles `CompilationDatabase.cpp` and `SourceMgrUtils.cpp`, and exports headers under `${MLIR_MAIN_INCLUDE_DIR}/mlir/Tools/lsp-server-support`.

## Control Flow
CMake creates the library, attaches LLVM `SupportLSP` as a component dependency, and publishes `MLIRSupport` as a public MLIR dependency. Downstream LSP libraries link this target instead of duplicating source-manager and compilation-database helpers.

## Dependencies
The target depends on LLVM LSP support and MLIR support utilities. The implementation files also rely on YAML parsing, `SourceMgr`, URI conversion, and path utilities supplied by those libraries.

## Integration Points
`MLIRLspServerLib` and `MLIRPdllLspServerLib` both link this support library. It is the common layer for URI/path mapping, source-manager range conversion, include discovery, hover text for includes, and compilation database loading.

## Risks
Because this library sits below multiple language servers, API or dependency changes can affect MLIR, PDLL, and TableGen LSP builds. Public dependency changes should be kept minimal to avoid expanding downstream link requirements.

## Test/build signals
Build success for `MLIRLspServerSupportLib`, `MLIRLspServerLib`, and `MLIRPdllLspServerLib` is the main signal. LSP tests involving source ranges, include hovers, and compilation database include directories should exercise this target.
