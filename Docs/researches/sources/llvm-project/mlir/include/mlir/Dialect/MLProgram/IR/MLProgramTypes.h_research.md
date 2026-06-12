# Research: sources/llvm-project/mlir/include/mlir/Dialect/MLProgram/IR/MLProgramTypes.h

## Purpose
This header exposes TableGen-generated MLProgram type declarations. It is the public C++ entry point for dialect-specific types such as graph ordering tokens.

## Important APIs/data structures
The exported declarations are generated through `GET_TYPEDEF_CLASSES` and `MLProgramTypes.h.inc`. The file includes MLIR `Types.h`, which provides the base type infrastructure used by generated typedef classes.

## Control flow
There is no runtime logic. The include guard wraps a dependency include and the generated typedef declaration include.

## Dependencies
The header depends on `MLProgramTypes.td` being processed by TableGen into `MLProgramTypes.h.inc`. It also depends on MLIR's core `Type` infrastructure.

## Integration points
`MLProgram.h` includes this file so operation declarations can use `MLProgram_TokenType`. Graph load/store and token-producing ops depend on the generated token type declaration.

## Risks
Generated declaration mismatches will surface as compile errors in operation declarations and implementation files. Adding new MLProgram types requires updating the TableGen file and ensuring CMake emits matching declaration/definition includes.

## Test/build signals
Compilation of MLProgram op users validates this header. Parser/printer tests for `!ml_program.token` validate generated type parsing and printing.
