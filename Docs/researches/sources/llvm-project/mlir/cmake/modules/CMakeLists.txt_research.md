# Research: sources/llvm-project/mlir/cmake/modules/CMakeLists.txt

## Purpose
Generates and installs MLIR's CMake package configuration files for build-tree and install-tree consumers.

## Important APIs/Data Structures
Uses `MLIR_INSTALL_PACKAGE_DIR`, `LLVM_INSTALL_PACKAGE_DIR`, `MLIR_EXPORTS`, global library lists, `configure_file`, `export`, `install_distribution_exports`, and install target helpers.

## Control Flow
It exports build-tree targets to `MLIRTargets.cmake`, configures build-tree `MLIRConfig.cmake`, copies module files beside that config, computes relative install paths, configures install-tree config/version files, and installs selected CMake helper modules when not building toolchain-only.

## Dependencies
Depends on CMake modules `GNUInstallPackageDir`, `ExtendPath`, `LLVMDistributionSupport`, and `FindPrefixFromConfig`, plus templates such as `MLIRConfig.cmake.in`.

## Integration Points
This file is the packaging bridge for out-of-tree MLIR consumers. It exposes include directories, tablegen executables, exported targets, and helper modules such as `AddMLIR.cmake` and `AddMLIRPython.cmake`.

## Risks
Build-tree configs may contain absolute paths while install-tree configs must remain relative. Missing global export properties or omitted helper modules can break downstream `find_package(MLIR)`.

## Test/Build Signals
Signals are generated config files under build `lib/cmake/mlir`, installable config files under `CMakeFiles`, and an `install-mlir-cmake-exports` target when IDE mode is off.
