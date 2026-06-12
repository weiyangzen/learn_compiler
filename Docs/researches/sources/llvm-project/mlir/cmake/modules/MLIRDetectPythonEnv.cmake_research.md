# Research: sources/llvm-project/mlir/cmake/modules/MLIRDetectPythonEnv.cmake

## Purpose
Configures Python and nanobind development dependencies needed for MLIR Python bindings.

## Important APIs/Data Structures
`MLIR_MINIMUM_PYTHON_VERSION` and macro `mlir_configure_python_dev_packages`.

## Control Flow
Unless disabled, the macro optionally primes Python3 discovery, finds Python3 interpreter/development module and optional stable ABI module, checks Python/Python3 virtualenv policy consistency, finds Python for nanobind, queries nanobind CMake/include directories from Python if needed, and requires nanobind 2.9.

## Dependencies
Depends on CMake `find_package(Python3)`, `find_package(Python)`, `find_package(nanobind)`, Python execution, and MLIR options such as `MLIR_ENABLE_PYTHON_STABLE_ABI`.

## Integration Points
Included by MLIR top-level and standalone example builds before using `AddMLIRPython.cmake` helpers.

## Risks
Different Python and Python3 search policies can select incompatible environments. Missing nanobind fails configuration. Stable ABI requires newer CMake support and Python components.

## Test/Build Signals
Signals are CMake status messages for Python includes/libraries, NumPy version, extension suffix, nanobind location/version, and successful continuation into Python binding targets.
