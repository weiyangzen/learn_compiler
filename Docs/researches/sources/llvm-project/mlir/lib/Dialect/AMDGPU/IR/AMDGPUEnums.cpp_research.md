# Research: sources/llvm-project/mlir/lib/Dialect/AMDGPU/IR/AMDGPUEnums.cpp

## Purpose
Provides generated AMDGPU enum implementation glue.

## Important APIs/data structures
The file includes `AMDGPUEnums.cpp.inc`, which supplies generated enum stringify/parse and related helper definitions.

## Control Flow
There is no local control flow beyond including generated code.

## Dependencies
Depends on `AMDGPUDialect.h`, dialect implementation support, LLVM string utilities, and generated enum includes.

## Integration Points
Enum helpers are used by AMDGPU attributes, operations, parsers, printers, verifiers, and lowering passes.

## Risks
All substantive behavior is generated, so TableGen changes can alter API names or enum semantics without local source changes. Missing generated dependencies manifest as compile errors.

## Test/build signals
Build depends on `MLIRAMDGPUEnumsGen`. Parser/printer tests for enum-valued AMDGPU attributes and operations provide runtime signal.
