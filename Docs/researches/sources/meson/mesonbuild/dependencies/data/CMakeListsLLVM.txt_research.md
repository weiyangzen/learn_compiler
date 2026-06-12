# Research: sources/meson/mesonbuild/dependencies/data/CMakeListsLLVM.txt

## Purpose
This CMake template implements LLVM-specific package discovery for Meson. It handles LLVM version selection, dynamic versus static LLVM linking, module-to-target mapping, optional modules, and normalized package variable export.

## Important APIs and Data Structures
Inputs include `LLVM_MESON_VERSIONS`, `LLVM_MESON_PACKAGE_NAMES`, `LLVM_MESON_REQUIRED_MODULES`, `LLVM_MESON_OPTIONAL_MODULES`, `LLVM_MESON_DYLIB`, and `ARCHS`. Output variables include `PACKAGE_FOUND`, `PACKAGE_VERSION`, `PACKAGE_INCLUDE_DIRS`, `PACKAGE_DEFINITIONS`, `PACKAGE_LIBRARIES`, `MESON_LLVM_TARGETS_<module>`, and `MESON_TARGET_TO_LLVM_<target>`.

## Control Flow
The script removes duplicate version candidates, loops through package names/versions with `find_package(LLVM ... CONFIG ...)`, and retries with architecture suffixes. It checks whether dynamic `LLVM` or static component targets are available. For each requested module, it either maps dynamic availability through `LLVM_DYLIB_COMPONENTS` heuristics or uses `llvm_map_components_to_libnames()` for static components. It then normalizes LLVM version, libraries, include dirs, and definitions.

## Dependencies
It depends on LLVM's CMake package functions and variables, including `llvm_map_components_to_libnames()`, `is_llvm_target_specifier()`, `LLVM_AVAILABLE_LIBS`, `LLVM_TARGETS_TO_BUILD`, `LLVM_DYLIB_COMPONENTS`, and imported targets such as `LLVM` and `LLVMCore`.

## Integration Points
LLVM-specific Meson dependency code can use this template instead of the generic CMake template. The Meson CMake trace parser consumes its normalized variables and module target mappings to build dependency compile and link arguments.

## Risks
LLVM's CMake exports vary by version, build configuration, and static/dynamic packaging. Dynamic component availability uses heuristics around pseudo-components, targets, and `LLVM_DYLIB_COMPONENTS`, which can misclassify unusual builds. Static mode requires static imported targets; package configurations without them will be marked not found.

## Test and Build Signals
Signals include `PACKAGE_FOUND`, `PACKAGE_VERSION`, module target variables, and `PACKAGE_LIBRARIES` pointing either to dynamic `LLVM` imported location or static LLVM libraries. Tests should cover dynamic LLVM, static component mapping, `all-targets`, optional modules, missing required modules, multiple requested versions, and architecture retry.
