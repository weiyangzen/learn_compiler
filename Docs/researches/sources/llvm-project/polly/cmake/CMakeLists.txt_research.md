# Research: sources/llvm-project/polly/cmake/CMakeLists.txt

## Purpose
Generates and installs Polly CMake package configuration files for both build-tree and install-tree consumption.

## Important APIs/data structures
Uses `POLLY_INSTALL_PACKAGE_DIR`, `POLLY_EXPORTS_FILE_NAME`, `POLLY_CONFIG_EXPORTED_TARGETS`, `POLLY_CONFIG_INCLUDE_DIRS`, `POLLY_CONFIG_LIBRARY_DIRS`, `POLLY_CONFIG_CODE`, and generated `PollyConfig.cmake`, `PollyConfigVersion.cmake`, and `PollyExports-*.cmake`.

## Control flow
The file includes helper modules, computes build/install CMake package directories, determines exported targets (`Polly`, `ISL_TARGET`, optionally `LLVMPolly`), records target types, generates ISL import code for bundled or external ISL, configures build-tree package files, generates imported target locations, then repeats the process for install-tree-relative paths and installs the files unless toolchain-only installation is requested.

## Dependencies
Depends on LLVM CMake helper modules `GNUInstallPackageDir`, `ExtendPath`, and `FindPrefixFromConfig`, target properties from Polly/ISL targets, and template files in the same directory.

## Integration points
Enables downstream CMake projects to `find_package(Polly)` and import Polly/ISL targets from build or install trees.

## Risks
Generated import locations must match target type and multi-config layout. Bundled versus external ISL changes exported include and target code substantially.

## Test/build signals
Validated by successful CMake generation/install and downstream package import tests, if present.
