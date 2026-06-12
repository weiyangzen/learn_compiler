# Research: sources/llvm-project/mlir/python/CMakeLists.txt

## Purpose
Defines the MLIR Python package build graph: pure Python source groups, generated dialect bindings from TableGen, nanobind/CAPI extension modules, shared CAPI aggregation, optional test/stub generation, and final assembly/install targets for the `mlir` Python modules.

## Important APIs/Data Structures
Important CMake APIs/macros are `include(AddMLIRPython)`, `declare_mlir_python_sources`, `declare_mlir_dialect_python_bindings`, `declare_mlir_dialect_extension_python_bindings`, `declare_mlir_python_extension`, `add_mlir_python_common_capi_library`, `mlir_generate_type_stubs`, `_flatten_mlir_python_targets`, `add_custom_target`, and `add_mlir_python_modules`. Key variables include `MLIRPythonModules_ROOT_PREFIX`, `PYTHON_SOURCE_DIR`, `MLIR_PYTHON_PACKAGE_PREFIX`, `_ADDL_TEST_SOURCES`, and `_declared_sources`.

## Control Flow
The file first declares structural source groups, then core pure-Python files, execution-engine files, and C API headers. It declares dialect Python bindings from local `.td` wrappers and associated Python customizers, declares transform dialect extensions, creates extension modules for core IR, dialect nanobind helpers, passes, interpreter support, and optional execution engine, then builds a common CAPI DSO. Optional stubgen targets are inserted before final packaging, and `add_mlir_python_modules` assembles the installable tree last.

## Dependencies
Depends on MLIR's CMake support module `AddMLIRPython`, the local Python source tree, generated TableGen dialect definitions, C++ binding sources under `lib/Bindings/Python`, CAPI libraries, LLVM support libraries, and build options such as `MLIR_INCLUDE_TESTS`, `MLIR_ENABLE_EXECUTION_ENGINE`, and `MLIR_PYTHON_STUBGEN_ENABLED`.

## Integration Points
This is the central integration point between C++ MLIR, TableGen-generated ODS Python bindings, pure Python dialect customizations, CAPI DSOs, and installation packaging. New dialect Python exposure generally requires entries here plus the corresponding `.td` wrapper and Python source/module target.

## Risks
Risks include dependency ordering problems between generated sources and extension imports, missing `ADD_TO_PARENT` links causing files not to package, mismatched dialect names versus generated modules, broad `RegisterEverything` linkage increasing build size, and stubgen import path sensitivity. Conditional test/execution-engine blocks can hide missing dependencies until specific build flags are enabled.

## Test/Build Signals
Build signals are CMake configuration, TableGen generation, extension compilation/linking, `mlir-python-sources`, `MLIRPythonCAPI`, and `MLIRPythonModules` targets. Test signals include Python import tests for core and dialect modules, package install layout checks, optional stubgen generation, and builds with/without tests and execution engine enabled.
