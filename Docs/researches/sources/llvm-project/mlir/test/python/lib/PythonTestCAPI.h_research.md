# Research: sources/llvm-project/mlir/test/python/lib/PythonTestCAPI.h

## Purpose
This header declares the exported C API surface for the PythonTest dialect support library used by MLIR Python tests.

## Important APIs/Data Structures
It declares the generated dialect handle include, `MLIR_CAPI_EXPORTED` functions for test attribute/type predicates and factories, `MlirTypeID` accessors, a tensor-value predicate, and `mlirPythonTestEmitDiagnosticWithNote`.

## Control Flow
There is no executable control flow. The header provides declarations consumed by the C++ implementation and nanobind module.

## Dependencies
It includes `PythonTestDialect.h.inc` and MLIR C API headers for IR and support. These provide `MlirContext`, `MlirAttribute`, `MlirType`, `MlirValue`, and export macros.

## Integration Points
This header is the contract between the C API implementation in `PythonTestCAPI.cpp` and Python bindings in `PythonTestModuleNanobind.cpp`.

## Risks
Changing names or signatures breaks nanobind bindings and any tests that load the shared library symbols. Export annotations are required for dynamic linking across platforms.

## Test/Build Signals
Compilation of `PythonTestCAPI.cpp` and `PythonTestModuleNanobind.cpp` validates the declarations. Runtime import of the test nanobind module confirms symbols are linked.
