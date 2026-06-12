# Research: sources/llvm-project/mlir/python/requirements.txt

## Purpose
This file declares Python package version constraints needed to build and run MLIR's Python bindings and runtime helpers.

## Important APIs/Data Structures
It is data rather than code. Build dependencies are `nanobind>=2.9, <3.0`, `PyYAML>=5.4.0, <=6.0.1`, and `typing_extensions>=4.12.2`. Runtime dependencies are `numpy>=2.1.0, <=2.1.2` and `ml_dtypes>=0.5.0, <=0.6.0`.

## Control Flow
There is no executable control flow. Package managers consume the constraints to provision the Python environment.

## Dependencies
The listed dependencies support native binding generation/build (`nanobind`), YAML processing (`PyYAML`), typing compatibility, NumPy-backed attributes/runtime memrefs, and low-precision dtype support.

## Integration Points
`numpy` is used by `mlir.ir` optional dense elements attribute builders and `mlir.runtime.np_to_memref`. `ml_dtypes` supports BF16 and float8 paths in runtime conversion. `nanobind` ties into native extension binding builds.

## Risks
Tight upper bounds can block newer Python environments or distro packages. Runtime helpers that assume NumPy or `ml_dtypes` are installed rely on these requirements being honored.

## Test/Build Signals
Build signals are successful installation of constrained packages and successful import/build of MLIR Python extension modules. Runtime signals include tests covering NumPy dense attributes and memref conversion.
