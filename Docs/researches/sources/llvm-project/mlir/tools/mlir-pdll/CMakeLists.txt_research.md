# Research: sources/llvm-project/mlir/tools/mlir-pdll/CMakeLists.txt

## Purpose
This CMake file builds `mlir-pdll`, the PDLL frontend/tablegen-style tool.

## Important APIs/data structures
- `LLVM_LINK_COMPONENTS` includes `Demangle`, `Support`, and `TableGen`.
- `LIBS` includes PDLL AST, codegen, ODS, parser, and core IR libraries.
- `add_tablegen(mlir-pdll MLIR_PDLL ...)` declares the installed/exported tool.
- `mlir_check_all_link_libraries` validates linkage.

## Control flow
CMake sets LLVM components and MLIR libraries, creates the tablegen-style executable from `mlir-pdll.cpp`, links the PDLL libraries privately, and runs link checks.

## Dependencies
It depends on LLVM TableGen support and MLIR PDLL libraries: `MLIRPDLLAST`, `MLIRPDLLCodeGen`, `MLIRPDLLODS`, and `MLIRPDLLParser`.

## Integration points
The tool participates in generation workflows and is exported as `MLIR_PDLL` for build-system use.

## Risks
Because the tool links TableGen, command-line option collisions are handled in the source by resetting the command-line parser. Removing the TableGen component without source changes may break option behavior.

## Test/build signals
Successful build produces the exported `mlir-pdll` tablegen tool with all PDLL frontend libraries linked.
