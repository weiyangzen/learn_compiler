# Research: sources/llvm-project/mlir/lib/Tools/CMakeLists.txt

## Purpose
This file enumerates MLIR tool subdirectories that participate in the `mlir/lib/Tools` build.

## Important APIs/data structures
The relevant CMake API is `add_subdirectory`. Listed tool families include LSP support and servers, `mlir-opt`, `mlir-query`, `mlir-reduce`, `mlir-tblgen`, `mlir-translate`, `PDLL`, `Plugins`, and `tblgen-lsp-server`.

## Control Flow
During configuration, CMake descends into each listed directory in order. Each child directory contributes its own libraries, tools, registrations, or plugin support.

## Dependencies
This file has no direct library dependencies. It depends structurally on the existence and validity of each child directory's CMake logic.

## Integration Points
The `PDLL` entry integrates the PDLL AST, ODS, parser, and code generation libraries with the wider MLIR tools build. The `mlir-translate` entry is relevant for target translation registrations such as SPIR-V and Wasm.

## Risks
Directory ordering can matter if child CMake files assume targets have already been declared. Removing or renaming a subdirectory here can silently exclude a tool subsystem from the build.

## Test/build signals
Configuration should visit every listed subdirectory without missing-path errors. Build signals include successful generation of MLIR tool targets and availability of PDLL-related libraries and translation tools in the configured build.
