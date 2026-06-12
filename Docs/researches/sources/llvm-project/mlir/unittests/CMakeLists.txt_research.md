# Research: sources/llvm-project/mlir/unittests/CMakeLists.txt

## Purpose
This top-level MLIR unittests CMake file defines the shared `add_mlir_unittest` wrapper and enumerates the MLIR unittest subdirectories. It also adds a gtest-related definition to silence `Wundef` warnings.

## Important APIs/Data Structures
The key CMake constructs are `add_definitions(-DGTEST_NO_LLVM_SUPPORT=0)`, `function(add_mlir_unittest test_dirname)`, `add_unittest(MLIRUnitTests ...)`, and a list of `add_subdirectory` calls for MLIR unittest areas.

## Control Flow
CMake first applies the gtest definition, then defines the helper function used by child directories. It unconditionally adds ABI, Analysis, Bytecode, Conversion, Debug, Dialect, Interfaces, IR, Parser, Pass, Support, Rewrite, TableGen, Target, and Transforms test directories. It adds ExecutionEngine tests only when `MLIR_ENABLE_EXECUTION_ENGINE` is true.

## Dependencies
The file depends on LLVM's `add_unittest` infrastructure and on child directories having their own CMake files. The optional ExecutionEngine branch depends on the MLIR execution engine build option.

## Integration Points
This file is the root registration point for MLIR unit tests inside the larger LLVM build. Child files in this work item rely on its `add_mlir_unittest` wrapper.

## Risks
Removing or renaming a subdirectory here can silently drop a whole category of tests from the build. Changing the wrapper affects every MLIR unittest target. Optional ExecutionEngine gating must stay aligned with available dependencies.

## Test/Build Signals
Successful CMake configuration of MLIR unittests and creation of child targets are the main build signals. The presence of Bytecode, Conversion, and Debug targets in the generated build confirms this file includes the relevant subdirectories.
