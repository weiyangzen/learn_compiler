# Research: sources/llvm-project/mlir/include/mlir/Conversion/ConvertToLLVM/ToLLVMInterface.td

## Purpose
Conversion to LLVM interfaces. It defines TableGen records used to generate C++ interface or binding support for clients that include the generated `.inc` files.

## Important APIs/Data Structures
- TableGen includes: `mlir/IR/OpBase.td`.
- TableGen classes: none declared directly.
- TableGen defs: `ConvertToLLVMAttrInterface`, `ConvertToLLVMOpInterface`, `ConvertToLLVMPatternInterface`.
- Interface method records: `3` method declarations, with interface markers `AttrInterface`, `OpInterface`, `DialectInterface`.

## Control Flow
TableGen consumes this file declaratively: included base records are loaded first, then local classes/defs (`ConvertToLLVMAttrInterface`, `ConvertToLLVMOpInterface`, `ConvertToLLVMPatternInterface`) are expanded into generated C++ declarations used by the matching headers and pass/interface registration code.

## Dependencies
It depends on TableGen records from `mlir/IR/OpBase.td`; generated consumers depend on the stability of the local def/class names.

## Integration Points
Integrated by MLIR conversion pass registration, `ConvertToLLVM` library builds, and downstream tools that populate rewrite patterns or create conversion passes.

## Risks
- conversion helper signatures affect many rewrite patterns and legalization paths
- TableGen record renames alter generated C++ APIs

## Test/Build Signals
- header guard `MLIR_CONVERSION_CONVERTTOLLVM_TOLLVMINTERFACE_TD` protects repeated inclusion
- TableGen generation is the primary build signal
- dialect conversion tests should verify pass registration and pattern legality
