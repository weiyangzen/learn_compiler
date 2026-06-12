# Research: sources/llvm-project/mlir/unittests/Dialect/SMT/CMakeLists.txt

## Purpose
This file defines the SMT dialect unittest target.

## Important APIs/Data Structures
It registers `AttributeTest.cpp` and `QuantifierTest.cpp` in `MLIRSMTTests`, then links `MLIRSMTDialect`.

## Control Flow
CMake groups SMT attribute and quantifier operation tests into one target with the dialect library.

## Dependencies
The target depends on the SMT dialect implementation.

## Integration Points
It makes SMT parser/printer, attribute, and custom builder tests part of the MLIR unittest build.

## Risks
New SMT unittest files must be added to this list. Tests requiring additional dialects may need extra link libraries.

## Test/Build Signals
Successful `MLIRSMTTests` build confirms SMT dialect symbols are available.
