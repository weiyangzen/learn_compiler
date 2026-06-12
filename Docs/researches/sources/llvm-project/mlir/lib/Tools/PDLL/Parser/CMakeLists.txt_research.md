# Research: sources/llvm-project/mlir/lib/Tools/PDLL/Parser/CMakeLists.txt

## Purpose
This CMake file defines the static PDLL parser library.

## Important APIs/data structures
The declared target is `MLIRPDLLParser`, created with `llvm_add_library(... STATIC ...)`. Sources are `CodeComplete.cpp`, `Lexer.cpp`, and `Parser.cpp`.

## Control Flow
CMake compiles the parser components into a static library, disables linking against the LLVM dylib for this target, and declares component and public library dependencies.

## Dependencies
The target links LLVM `Support` and `TableGen` components and publicly links `MLIRPDLLAST`, `MLIRSupport`, and `MLIRTableGen`.

## Integration Points
This library consumes the AST library and exposes PDLL parsing and code completion support to PDLL tools, code generators, and LSP-related components.

## Risks
Static linkage and `DISABLE_LLVM_LINK_LLVM_DYLIB` can matter for downstream build composition. Missing `MLIRTableGen` or LLVM `TableGen` would break parser integration with ODS-derived data.

## Test/build signals
Build signal is successful creation of `MLIRPDLLParser`. Functional signals include lexer/parser tests, code completion tests, and tools linking the static parser without duplicate symbol or missing dependency errors.
