# Research: sources/llvm-project/mlir/tools/tblgen-lsp-server/CMakeLists.txt

## Purpose
This CMake file defines the `tblgen-lsp-server` executable target for the TableGen language server.

## Important APIs/Data Structures
It defines a local `LIBS` list containing `TableGenLspServerLib`, then uses `add_mlir_tool`, `target_link_libraries`, `llvm_update_compile_flags`, and `mlir_check_all_link_libraries`.

## Control Flow
CMake creates the tool from `tblgen-lsp-server.cpp`, adds `TableGenLspServerLib` as a target dependency, links the same library privately, applies LLVM compile flags, and checks MLIR link libraries.

## Dependencies
The executable depends directly on `TableGenLspServerLib`; transitive dependencies are expected to come from that library target.

## Integration Points
This target packages the main function that calls `TableGenLspServerMain`. It is part of the MLIR tools build and install flow governed by `add_mlir_tool`.

## Risks
The target is thin, so most risk lies in the linked library. If `TableGenLspServerLib` is not available in the configured build, CMake target generation or linking fails.

## Test/Build Signals
Successful CMake target creation and linking are the main build signals. Runtime smoke testing consists of starting `tblgen-lsp-server` and verifying it can initialize through the LSP transport.
