# Research: sources/llvm-project/mlir/lib/Dialect/Async/Transforms/CMakeLists.txt

## Purpose
Defines the `MLIRAsyncTransforms` dialect library that builds the async transform implementations, including async parallel-for, runtime ref-counting, runtime ref-counting optimization, async-to-runtime lowering, and shared pass details.

## Important APIs/data structures
The main CMake API is `add_mlir_dialect_library(MLIRAsyncTransforms ...)`. Source members are `AsyncParallelFor.cpp`, `AsyncRuntimeRefCounting.cpp`, `AsyncRuntimeRefCountingOpt.cpp`, `AsyncToAsyncRuntime.cpp`, and `PassDetail.cpp`. It declares generated pass dependency `MLIRAsyncPassIncGen`.

## Control Flow
CMake collects sources, adds the async include directory as an additional header root, declares the TableGen pass dependency, and links public MLIR libraries needed by all async transforms.

## Dependencies
Public link dependencies include Arith, Async, Func, FunctionInterfaces, IR, Pass, SCF, SCFToControlFlow, Transforms, and TransformUtils. These match the transform implementations' use of dialect conversion, CFG lowering, function operations, and region utilities.

## Integration Points
Downstream tools or libraries link `MLIRAsyncTransforms` to obtain registered async transform pass implementations. The generated pass include dependency ensures pass base classes and factory declarations exist before compilation.

## Risks
Missing a linked dialect library will surface as unresolved symbols or dialect registration failures. Adding a new async transform source without adding it here prevents it from building into the library.

## Test/build signals
The primary signal is successful CMake/Ninja build of `MLIRAsyncTransforms`. Pass tests that instantiate async transform pipelines also validate that generated pass definitions and linked dependencies are complete.
