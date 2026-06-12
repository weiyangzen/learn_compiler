# Research: sources/llvm-project/mlir/include/mlir/Bytecode/BytecodeOpInterface.td

## Purpose
Bytecode OpInterface. It defines TableGen records used to generate C++ interface or binding support for clients that include the generated `.inc` files.

## Important APIs/Data Structures
- TableGen includes: `mlir/IR/OpBase.td`.
- TableGen classes: none declared directly.
- TableGen defs: `BytecodeOpInterface`.
- Interface method records: `2` method declarations, with interface markers `OpInterface`.

## Control Flow
TableGen consumes this file declaratively: included base records are loaded first, then local classes/defs (`BytecodeOpInterface`) are expanded into generated C++ declarations used by the matching headers and pass/interface registration code.

## Dependencies
It depends on TableGen records from `mlir/IR/OpBase.td`; generated consumers depend on the stability of the local def/class names.

## Integration Points
Integrated by dialect bytecode interfaces, bytecode reader/writer entry points, operation interfaces, and the generated interface code listed by the Bytecode CMake file.

## Risks
- format/version mismatches can break round-trip compatibility
- TableGen record renames alter generated C++ APIs

## Test/Build Signals
- header guard `MLIR_BYTECODE_BYTECODEOPINTERFACES` protects repeated inclusion
- TableGen generation is the primary build signal
- APIs expose success/failure results for negative-path tests
- bytecode parse/write round-trip and version compatibility tests should cover consumers
