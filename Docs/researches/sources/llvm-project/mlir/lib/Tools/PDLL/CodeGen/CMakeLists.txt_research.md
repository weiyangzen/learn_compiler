# Research: sources/llvm-project/mlir/lib/Tools/PDLL/CodeGen/CMakeLists.txt

## Purpose
This CMake file defines the PDLL code generation library.

## Important APIs/data structures
The declared target is `MLIRPDLLCodeGen`, built from `CPPGen.cpp` and `MLIRGen.cpp`.

## Control Flow
`add_mlir_library` compiles both generators into a single library and exposes public link dependencies.

## Dependencies
The target links publicly against `MLIRParser`, `MLIRPDLLAST`, `MLIRPDLDialect`, and `MLIRSupport`. These cover parsing embedded MLIR attributes/types, consuming PDLL AST, emitting PDL IR, and using common MLIR/LLVM utilities.

## Integration Points
This library is the bridge from parsed PDLL AST to either PDL MLIR modules or generated C++ pattern modules. It depends on the AST and is consumed by tools that compile PDLL.

## Risks
Because both C++ and MLIR generation live in one target, consumers get dependencies for both paths. Missing `MLIRParser` would break `MLIRGen.cpp` attribute/type parsing, and missing `MLIRPDLDialect` would break PDL op construction.

## Test/build signals
Build signal is successful creation of `MLIRPDLLCodeGen`. Functional signals include PDLL-to-MLIR generation tests, generated C++ text checks, and downstream tool linkage.
