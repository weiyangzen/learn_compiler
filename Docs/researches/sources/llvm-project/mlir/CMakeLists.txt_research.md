# Research: sources/llvm-project/mlir/CMakeLists.txt

## Purpose
Top-level MLIR CMake configuration. It supports both in-tree and standalone builds, configures MLIR options, Python bindings, tablegen tools, subdirectories, install targets, and distribution targets.

## Important APIs/Data Structures
Defines cache variables such as `MLIR_ENABLE_EXECUTION_ENGINE`, runner toggles, `MLIR_INCLUDE_TESTS`, `MLIR_BUILD_MLIR_C_DYLIB`, `MLIR_LINK_MLIR_DYLIB`, Python binding variables, and aggregate install targets `mlir-headers` and `mlir-libraries`.

## Control Flow
The file sets policies and LLVM integration, configures compiler warnings and generated config headers, creates header/doc meta-targets, sets feature options, optionally configures Python/nanobind, adds tablegen tools before include/lib directories, then adds tests, tools, Python, examples, docs, CMake package modules, benchmarks, and distribution targets.

## Dependencies
Depends on LLVM CMake modules (`HandleLLVMOptions`, `AddLLVM`, `TableGen`), local `AddMLIR`, `IRDLToCpp`, optional `MLIRDetectPythonEnv`, compiler feature checks, and LLVM build variables.

## Integration Points
This is the central build graph root for MLIR. It exports generated include paths, controls whether examples and Python bindings are built, installs headers/libraries, and populates global properties consumed by `mlir/cmake/modules/CMakeLists.txt`.

## Risks
Ordering matters: tablegen tools must be configured before users, and tools are added late so global library properties are populated. Python stubgen is disabled for cross-compiling/sanitizers. Shared-library flags such as `-Bsymbolic` are rejected due to TypeID constraints.

## Test/Build Signals
Configure success, generated `mlir-config.h`, populated `mlir-headers`/`mlir-libraries`, optional `check-mlir`/unit tests, installed headers/libraries, and valid `MLIRConfig.cmake` generation are the main build signals.
