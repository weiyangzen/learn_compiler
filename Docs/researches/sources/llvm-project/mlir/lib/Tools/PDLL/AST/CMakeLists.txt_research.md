# Research: sources/llvm-project/mlir/lib/Tools/PDLL/AST/CMakeLists.txt

## Purpose
This CMake file defines the PDLL AST support library.

## Important APIs/data structures
The declared target is `MLIRPDLLAST`. Source files are `Context.cpp`, `Diagnostic.cpp`, `NodePrinter.cpp`, `Nodes.cpp`, and `Types.cpp`.

## Control Flow
`add_mlir_library` creates the library and compiles the AST context, diagnostics, node storage, type storage, and printer implementation as one unit. Public link libraries are attached afterward.

## Dependencies
The target links publicly against `MLIRPDLLODS` and `MLIRSupport`. The ODS dependency is required because AST operation types and nodes can reference ODS operation metadata.

## Integration Points
The PDLL parser and code generators consume `MLIRPDLLAST`. It provides the common in-memory representation shared between source parsing, semantic processing, debug printing, and generation to PDL or C++.

## Risks
Because this is a public library, changes to its linked dependencies can propagate through parser and codegen targets. Missing `MLIRPDLLODS` would break AST types that hold ODS operation pointers.

## Test/build signals
Build signal is successful creation of `MLIRPDLLAST`. Downstream signals are successful linkage of `MLIRPDLLParser` and `MLIRPDLLCodeGen`, plus parser/codegen tests that instantiate and inspect AST nodes.
