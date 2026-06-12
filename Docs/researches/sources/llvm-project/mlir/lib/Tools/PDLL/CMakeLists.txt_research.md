# Research: sources/llvm-project/mlir/lib/Tools/PDLL/CMakeLists.txt

## Purpose
This CMake file groups the PDLL tool libraries by adding each PDLL subsystem directory.

## Important APIs/data structures
The file uses `add_subdirectory` for `AST`, `CodeGen`, `ODS`, and `Parser`.

## Control Flow
When the parent tools build enters `PDLL`, CMake evaluates these four subdirectories. Each subdirectory declares one library target for its subsystem.

## Dependencies
This file has no direct link dependencies. Its correctness depends on the child CMake files declaring compatible targets: `MLIRPDLLAST`, `MLIRPDLLCodeGen`, `MLIRPDLLODS`, and `MLIRPDLLParser`.

## Integration Points
The directory-level integration makes PDLL AST, ODS metadata, parser, and code generators available to MLIR tools such as the PDLL LSP server or PDLL-based generators.

## Risks
Removing a subdirectory here excludes an entire PDLL subsystem from the tools build. Reordering may matter if future child CMake files introduce target dependencies that require earlier declarations.

## Test/build signals
Configuration should descend into all four child directories. Build signal is successful creation of all PDLL library targets and downstream tools that link them.
