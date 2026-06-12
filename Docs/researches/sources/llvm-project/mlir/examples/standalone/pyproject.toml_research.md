# Research: sources/llvm-project/mlir/examples/standalone/pyproject.toml

## Purpose
Defines Python packaging metadata and scikit-build-core configuration for building the standalone MLIR Python bindings as a wheel/package.

## Important APIs/Data Structures
Project metadata `standalone-python-bindings`, dependency bounds, build-system requirements `scikit-build-core`, `typing_extensions`, `nanobind`, and CMake defines such as `MLIR_DIR`, `MLIR_ENABLE_BINDINGS_PYTHON`, `MLIR_BINDINGS_PYTHON_NB_DOMAIN`, and `MLIR_PYTHON_PACKAGE_PREFIX`.

## Control Flow
Package builds invoke CMake from the project root, build target `StandalonePythonModules`, install component `StandalonePythonModules`, and map environment variables into CMake cache definitions.

## Dependencies
Depends on Python packaging tools, CMake/Ninja by default, installed MLIR CMake package via `MLIR_DIR`, nanobind, NumPy, PyYAML, and `ml_dtypes`.

## Integration Points
Integrates the standalone CMake project with Python packaging workflows, placing `_mlir_libs`, dialects, and package modules under `mlir_standalone`.

## Risks
Dependency version caps may need maintenance. `MLIR_DIR` is effectively required despite defaulting to empty. Visibility and nanobind domain settings are important to avoid binding collisions.

## Test/Build Signals
Signals are successful wheel/build target completion and installation of the `StandalonePythonModules` component.
