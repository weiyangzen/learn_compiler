# Research: sources/llvm-project/mlir/cmake/modules/AddMLIRPython.cmake

## Purpose
Defines the CMake API for declaring, building, installing, and packaging MLIR Python sources, nanobind extensions, common C API libraries, dialect Python bindings, and type stubs.

## Important APIs/Data Structures
`declare_mlir_python_sources`, `mlir_generate_type_stubs`, `declare_mlir_python_extension`, `build_nanobind_lib`, `add_mlir_python_modules`, dialect binding declaration helpers, `mlir_python_setup_extension_rpath`, `add_mlir_python_common_capi_library`, `_flatten_mlir_python_targets`, `add_mlir_python_sources_target`, and `add_mlir_python_extension`.

## Control Flow
Projects declare source/interface targets that carry custom `mlir_python_*` properties. `add_mlir_python_modules` flattens the dependency DAG, builds needed support libraries and extensions, copies or symlinks pure sources, wires common C API libraries, configures RPATH, and creates install targets. Stub generation runs nanobind `stubgen.py` with controlled import paths.

## Dependencies
Depends on `AddMLIR.cmake`, nanobind CMake APIs, Python/Python3 targets, LLVM install helpers, MLIR C API aggregate support, and CMake generator expressions.

## Integration Points
Used by core MLIR Python bindings and the standalone example package. It enables relocatable package roots and separate nanobind domains so external bindings can coexist with upstream MLIR bindings.

## Risks
Python environment detection, stubgen import paths, stable ABI, free-threaded ABI, platform RPATH, and Windows DLL behavior are all sensitive. Incorrect nanobind domains can cause type collisions; wrong `PYTHONPATH` can double-import extensions.

## Test/Build Signals
Signals include built `_mlir_libs` extensions, generated `.pyi` stubs when enabled, copied/symlinked Python sources, common C API shared libraries, and install components such as `StandalonePythonModules` or core MLIR Python modules.
