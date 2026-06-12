# Research: sources/llvm-project/mlir/lib/Dialect/Async/IR/CMakeLists.txt

## Purpose

`Async/IR/CMakeLists.txt` defines the `MLIRAsyncDialect` library target that builds the Async dialect IR implementation.

## Important APIs/data structures

- `add_mlir_dialect_library(MLIRAsyncDialect Async.cpp ...)` creates the Async dialect library.
- `ADDITIONAL_HEADER_DIRS` points to `${MLIR_MAIN_INCLUDE_DIR}/mlir/Dialect/Async`.
- `DEPENDS MLIRAsyncOpsIncGen` ensures generated Async op/type headers are available.
- Public link libraries include call, control-flow, function, infer-type, dialect, and core IR interfaces/libraries.

## Control Flow

CMake compiles `Async.cpp` into `MLIRAsyncDialect`, ordering compilation after Async TableGen generation. Public dependencies are exported so consumers using generated Async op interfaces get the needed MLIR symbols.

## Dependencies

The target depends on generated Async op/type definitions and MLIR interfaces: CallInterfaces, ControlFlowInterfaces, FunctionInterfaces, InferTypeOpInterface, Dialect, and IR.

## Integration Points

Async transforms and runtime lowering libraries link against `MLIRAsyncDialect`. MLIR tools that parse, verify, or transform Async IR need this target.

## Risks

Generated include dependencies are essential for parallel builds. Missing interface link libraries can cause downstream link failures because generated Async ops implement those interfaces.

## Test/build signals

Build signals include successful `MLIRAsyncDialect` target creation and generation of `MLIRAsyncOpsIncGen`. Test signals are indirect through Async dialect parse/verify/canonicalization tests and transform tests linking this library.
