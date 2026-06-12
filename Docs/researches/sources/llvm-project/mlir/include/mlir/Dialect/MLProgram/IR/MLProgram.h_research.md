# Research: sources/llvm-project/mlir/include/mlir/Dialect/MLProgram/IR/MLProgram.h

## Purpose
This is the main public C++ include for the MLProgram dialect. It gathers dialect, attribute, type, interface, and generated operation declarations so clients can use MLProgram IR operations in C++ code.

## Important APIs/data structures
The header exposes `MLProgramDialect` through `MLProgramOpsDialect.h.inc` and operation classes through `MLProgramOps.h.inc` under `GET_OP_CLASSES`. It also includes the MLProgram attribute and type headers. Interfaces pulled in include bytecode, region kind, symbol table, call, control flow, function, and side-effect interfaces.

## Control flow
There is no runtime control flow in this header. Preprocessor control flow defines the include guard, includes dependencies, then uses generated include fragments to declare the dialect and operation classes.

## Dependencies
Dependencies include MLIR core IR headers, operation definition/implementation support, symbol table support, interface headers, and generated files produced from MLProgram TableGen definitions. It also depends on generated attribute/type declarations being available through their public headers.

## Integration points
Dialect implementations, passes, parser/printer code, and downstream transformations include this file to reference MLProgram ops such as functions, subgraphs, globals, token operations, loads, stores, returns, and outputs.

## Risks
Generated include ordering matters: attributes and types must be visible before generated operation declarations that reference them. Missing generated files indicate a CMake/TableGen configuration issue rather than a local C++ syntax issue.

## Test/build signals
Compilation of any target including MLProgram ops is the main signal. Parser/printer and dialect registration tests indirectly validate that generated dialect and operation declarations match implementation files.
