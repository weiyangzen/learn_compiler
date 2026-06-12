# Research: sources/llvm-project/mlir/examples/standalone/python/CMakeLists.txt

## Purpose
Builds the standalone Python package, generated dialect bindings, nanobind extension, common C API library, optional type stubs, and installable module tree.

## Important APIs/Data Structures
`declare_mlir_python_sources`, `declare_mlir_dialect_python_bindings`, `declare_mlir_python_extension`, `add_mlir_python_common_capi_library`, `mlir_generate_type_stubs`, and `add_mlir_python_modules`.

## Control Flow
The file declares source groups, tablegen-generated Python op bindings, the `_standaloneDialectsNanobind` extension, an aggregate C API library, optional stubgen outputs for core and standalone extensions, then creates the `StandalonePythonModules` package target.

## Dependencies
Depends on `AddMLIRPython`, `StandaloneCAPI`, MLIR Python source targets, MLIR C API libraries, nanobind, and generated tablegen files.

## Integration Points
This is the Python binding bridge between the standalone C++/C API dialect and importable `mlir_standalone` modules.

## Risks
Stub generation is tightly coupled to extension output paths and whether the build is external. Wrong package prefix/domain can produce import failures or nanobind type collisions.

## Test/Build Signals
Signals are built `_mlir_libs` extensions, generated `_standalone_ops_gen.py`, optional `.pyi` files, and passing standalone Python lit smoketest.
