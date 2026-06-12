# Research: sources/llvm-project/mlir/lib/Dialect/Bufferization/Transforms/CMakeLists.txt

## Purpose
Defines the `MLIRBufferizationTransforms` library containing bufferization passes, analyses, and transform utilities.

## Important APIs/data structures
Uses `add_mlir_dialect_library(MLIRBufferizationTransforms ...)`. Sources include one-shot bufferization, deallocation, buffer optimizations, out-param conversion, utilities, view-flow analysis, empty tensor handling, func interface models, lower deallocations, ownership deallocation, tensor copy insertion, and allocation liveness optimization. Generated dependencies are `MLIRBufferizationPassIncGen` and `MLIRBufferizationEnumsIncGen`.

## Control Flow
CMake compiles all listed transform sources into one public library, declares generated pass/enum dependencies, and links all dialect/interface libraries needed by transform implementations.

## Dependencies
Public links include Arith, BufferizationDialect, CallInterfaces, ControlFlowInterfaces, Func, FunctionInterfaces, InferTypeOpInterface, IR, MemRef, Pass, Tensor, SCF, SideEffectInterfaces, SubsetOpInterface, Transforms, ViewLikeInterface, and Support.

## Integration Points
This is the main library for bufferization pass factories and helper APIs. Pipelines, transform dialect ops, and tools link it to run bufferization.

## Risks
Adding a transform source without listing it here excludes it from the pass library. Missing dependencies can break downstream pass registration or link only when particular passes are used.

## Test/build signals
Successful build confirms generated pass definitions and link closure. Runtime pass tests validate that all pass factories from generated `Passes.h.inc` are available.
