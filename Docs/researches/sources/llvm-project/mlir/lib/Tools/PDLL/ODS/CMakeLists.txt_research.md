# Research: sources/llvm-project/mlir/lib/Tools/PDLL/ODS/CMakeLists.txt

## Purpose
This CMake file defines the PDLL ODS metadata support library.

## Important APIs/data structures
The declared target is `MLIRPDLLODS`, built from `Constraint.cpp`, `Context.cpp`, `Dialect.cpp`, and `Operation.cpp`.

## Control Flow
`add_mlir_library` compiles ODS metadata containers and attaches public dependencies.

## Dependencies
The library links publicly against `MLIRSupport`. It provides metadata classes without directly linking parser or code generation libraries.

## Integration Points
`MLIRPDLLAST` links against this library because AST operation types can point at ODS operations. Parser and codegen consume ODS context data indirectly through AST and directly where operation metadata is needed.

## Risks
Keeping ODS support independent avoids cycles; adding dependencies from ODS back to AST/parser/codegen would risk layering problems.

## Test/build signals
Build signal is successful creation of `MLIRPDLLODS`. Functional signals include tests that register ODS dialects, constraints, and operations and print the ODS context deterministically.
