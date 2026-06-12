# Research: sources/llvm-project/mlir/unittests/ABI/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRABITests` unit test target for ABI-related tests.

## Important APIs/Data Structures
It uses `add_mlir_unittest` to list `ABIRewriteContextTest.cpp`, `ABITypeMapperTest.cpp`, and `TestTargetTest.cpp`, then `mlir_target_link_libraries` to link required MLIR components.

## Control Flow
CMake creates the test executable from the three listed source files and links `MLIRABI`, `MLIRDataLayoutInterfaces`, `MLIRDLTIDialect`, and `MLIRIR` privately.

## Dependencies
The target depends on ABI support, data layout interfaces, the DLTI dialect, and core MLIR IR. GoogleTest support is supplied by the MLIR unittest infrastructure.

## Integration Points
This file integrates ABI tests into the MLIR unittest build. It also determines which ABI test sources are compiled together, so additions to ABI tests must be reflected here.

## Risks
Missing libraries would surface as compile or link failures. If new ABI tests require additional dialects or support libraries, this file must be updated.

## Test/Build Signals
Successful build of `MLIRABITests` and passing execution of that target are the direct signals.
