# Research: sources/llvm-project/mlir/lib/Conversion/ControlFlowToSPIRV/CMakeLists.txt

## Purpose
Defines the `MLIRControlFlowToSPIRV` conversion library for ControlFlow dialect to SPIR-V branch lowering.

## Important APIs/data structures
Uses `add_mlir_conversion_library` with `ControlFlowToSPIRV.cpp` and `ControlFlowToSPIRVPass.cpp`, plus generated conversion pass dependency.

## Control Flow
CMake compiles pattern and pass sources into one library, exposes SPIR-V/IR headers, and links SPIR-V conversion libraries and ControlFlow support.

## Dependencies
Links IR, ControlFlow dialect, Pass, SPIRVDialect, SPIRVConversion, Support, and TransformUtils.

## Integration Points
The target is used by SPIR-V conversion pipelines to lower CFG branch operations to SPIR-V branch operations.

## Risks
SPIR-V conversion options and target environment come from linked SPIR-V conversion libraries; dependency omissions break pass behavior.

## Test/build signals
Build success and conversion tests for branch, conditional branch, block argument legalization, and SPIR-V target option behavior.
