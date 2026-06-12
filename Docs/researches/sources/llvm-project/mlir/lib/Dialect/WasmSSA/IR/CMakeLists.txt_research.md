# Research: sources/llvm-project/mlir/lib/Dialect/WasmSSA/IR/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRWasmSSADialect` library containing WasmSSA operations, dialect registration, interfaces, and type constraints.

## Important APIs/data structures
- The build target is declared with `add_mlir_dialect_library(MLIRWasmSSADialect ...)`.
- Sources are `WasmSSAOps.cpp`, `WasmSSADialect.cpp`, `WasmSSAInterfaces.cpp`, and `WasmSSATypes.cpp`.
- Generated dependencies are `MLIRWasmSSAOpsIncGen` and `MLIRWasmSSAInterfacesIncGen`.
- Public link libraries include CastInterfaces, DataLayoutInterfaces, Dialect, InferTypeOpInterface, IR, and Support; FunctionInterfaces is private.

## Control Flow
CMake creates the dialect library, declares the include root for WasmSSA headers, ensures generated TableGen files are available before compilation, and links public/private MLIR dependencies.

## Dependencies
The source files require generated operation/type/interface declarations, symbol/function interfaces, cast/data-layout/infer-type interfaces, and core MLIR IR support.

## Integration Points
Consumers link `MLIRWasmSSADialect` to parse, verify, and manipulate WasmSSA IR. The target owns all current WasmSSA dialect implementation sources.

## Risks
Dependency correctness is important because several source files include generated `.inc` files and use interface verifiers. If TableGen dependencies are incomplete, parallel builds can race. If new op implementations use new interfaces, the link set must be updated.

## Test/build signals
The key signal is successful generation and compilation of WasmSSA op/type/interface includes and the dialect library. Parser/verifier tests for `wasmssa` operations provide functional validation.
