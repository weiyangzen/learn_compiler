# Research: sources/llvm-project/mlir/test/python/lib/PythonTestDialect.h

## Purpose
This header declares the generated PythonTest dialect C++ classes used by the Python bindings test library.

## Important APIs/Data Structures
It includes MLIR dialect infrastructure, `BytecodeOpInterface`, `InferTypeOpInterface`, and generated declarations for the dialect, attributes, types, and operations through `PythonTestDialect.h.inc`, `PythonTestAttributes.h.inc`, `PythonTestTypes.h.inc`, and `PythonTestOps.h.inc`.

## Control Flow
There is no runtime flow in the header. Macro definitions select which generated declaration sections are included.

## Dependencies
It depends on MLIR IR and interface headers plus generated TableGen files produced by the PythonTest dialect definitions.

## Integration Points
This is the shared C++ declaration point for `PythonTestDialect.cpp`, `PythonTestCAPI.cpp`, and any binding code needing concrete test dialect classes.

## Risks
Macro/include ordering is sensitive. Interface includes must stay aligned with generated operation declarations; otherwise generated classes may fail to compile.

## Test/Build Signals
The C++ build of the Python test dialect and C API validates this header. Runtime tests indirectly validate that generated classes are present and registered.
