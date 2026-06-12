# Research: sources/llvm-project/mlir/include/mlir/Bindings/Python/PythonBindings.td

## Purpose
Part of the LLVM Project, under the Apache License v2.0 with LLVM Exceptions.. It defines TableGen records used to generate C++ interface or binding support for clients that include the generated `.inc` files.

## Important APIs/Data Structures
- TableGen includes: none declared directly.
- TableGen classes: `PythonTypeName`, `PythonAttrType`.
- TableGen defs: none declared directly.
- Interface method records: `0` method declarations, with interface markers none declared directly.

## Control Flow
TableGen consumes this file declaratively: included base records are loaded first, then local classes/defs (`PythonTypeName`, `PythonAttrType`) are expanded into generated C++ declarations used by the matching headers and pass/interface registration code.

## Dependencies
It depends on TableGen records from none declared directly; generated consumers depend on the stability of the local def/class names.

## Integration Points
Integrated by MLIR Python extension modules and nanobind type casters; it also reaches the C support API for callback and raw file descriptor stream interop.

## Risks
- Python reference/GIL and exception behavior must remain consistent across binding call paths
- TableGen record renames alter generated C++ APIs

## Test/Build Signals
- header guard `PYTHON_BINDINGS_TD` protects repeated inclusion
- TableGen generation is the primary build signal
- Python binding tests should cover casting, callbacks, and exception propagation
