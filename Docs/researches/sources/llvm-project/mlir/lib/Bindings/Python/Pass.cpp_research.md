# Research: sources/llvm-project/mlir/lib/Bindings/Python/Pass.cpp

## Purpose
This file implements the Python `mlir.passmanager` binding layer, exposing MLIR pass-manager construction, textual pipeline parsing, execution, diagnostics, IR printing, timing/statistics controls, and Python-defined external passes.

## Important APIs/data structures
`PyPassManager` is an owning RAII wrapper around `MlirPassManager` with move semantics, capsule interop, and a testing-only release method. `PyMlirPassDisplayMode` maps MLIR pass-statistics display modes. `PyMlirExternalPass` wraps `MlirExternalPass` and exposes `signal_pass_failure`. `populatePassManagerSubmodule` binds `PassManager.__init__`, `_CAPIPtr`, `_CAPICreate`, `enable_ir_printing`, `enable_verifier`, `enable_timing`, `enable_statistics`, static `parse`, overloaded `add`, `run`, and `__str__`.

## Control Flow
Creating a `PassManager` calls `mlirPassManagerCreateOnOperation` for an anchor op. Parsing creates a pass manager, calls `mlirParsePassPipeline`, and raises `ValueError` with accumulated diagnostics on failure. Adding textual pipelines delegates to `mlirOpPassManagerAddPipeline`. Adding a Python callable pass allocates a fresh `MlirTypeID`, builds `MlirExternalPassCallbacks`, retains/releases the callable through construct/destruct callbacks, and invokes the callable with `(operation, ExternalPass)` during pass execution. Running the manager captures MLIR diagnostics and raises `MLIRError` on pipeline failure.

## Dependencies
The implementation depends on `mlir-c/Pass.h`, `mlir-c/Bindings/Python/Interop.h`, `Globals.h`, `IRCore.h`, `Nanobind.h`, and the wrapper types used by `DefaultingPyMlirContext`, `PyOperationBase`, `PyPrintAccumulator`, and `PyMlirContext::ErrorCapture`.

## Integration Points
`MainModule.cpp` registers this file through `populatePassManagerSubmodule` under `_mlir.passmanager`. Side-effect registration modules such as `_mlirRegisterEverything`, `_mlirLinalgPasses`, and `_mlirSparseTensorPasses` determine which textual pass names can be parsed. Capsule interop lets other Python or extension code exchange raw pass-manager handles.

## Risks
Python external passes cannot be cloned; pipelines or pass-manager behaviors that require cloning will throw. The callback calls the Python callable from C++ and depends on nanobind/GIL behavior being valid in pass execution context. The IR printing implementation applies `largeElementsLimit` to both element attributes and resource strings before optionally applying `largeResourceLimit`, so option interactions should be tested. `_testing_release` intentionally leaks the raw manager and must remain test-only.

## Test/build signals
Build signals include successful linking against MLIR pass C APIs and Python capsule interop. Runtime tests should parse valid/invalid pipelines, round-trip `str(pm)`, run a simple pipeline on a module, exercise verifier/timing/statistics/IR printing toggles, and verify Python-defined passes can observe an operation and signal failure with an `MLIRError`.
