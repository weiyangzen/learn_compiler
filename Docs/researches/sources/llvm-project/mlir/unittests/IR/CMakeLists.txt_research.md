# Research: sources/llvm-project/mlir/unittests/IR/CMakeLists.txt

## Purpose
This CMake file defines the broad `MLIRIRTests` target that builds MLIR IR unit tests, including every IR source listed in this work item.

## Important APIs/Data Structures
It uses `add_mlir_unittest`, `target_include_directories`, `mlir_target_link_libraries`, and `target_link_libraries`. It also declares a dependency on `MLIRTestInterfaceIncGen`.

## Control Flow
CMake enumerates IR test source files, registers generated-interface dependency ordering, adds the test dialect include path from the build tree, links `MLIRIR`, and links bytecode writer, test dialect, and remark streamer libraries.

## Dependencies
Explicit dependencies include `MLIRIR`, `MLIRBytecodeWriter`, `MLIRTestDialect`, `MLIRRemarkStreamer`, and generated test interface headers.

## Integration Points
This file is the build integration point for core IR tests and generated test dialect/interface artifacts.

## Risks
The target includes files beyond this work item; editing source lists can affect unrelated IR tests. Missing generated-header dependencies would cause nondeterministic compile failures.

## Test/Build Signals
Successful build of `MLIRIRTests` signals that core IR tests can compile against the generated test dialect/interfaces and required MLIR IR support libraries.
