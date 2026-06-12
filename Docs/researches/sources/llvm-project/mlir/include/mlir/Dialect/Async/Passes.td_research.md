# Research: sources/llvm-project/mlir/include/mlir/Dialect/Async/Passes.td

## Purpose
Defines TableGen metadata for Async dialect passes.

## Important APIs/Data Structures
Passes include `async-parallel-for`, `async-to-async-runtime`, `async-func-to-async-runtime`, `async-runtime-ref-counting`, `async-runtime-ref-counting-opt`, and policy-based runtime ref counting.

## Control Flow
Pass TableGen emits constructors, options, registration helpers, C API fragments, and documentation. Pipelines use the generated pass factories to transform high-level async operations into runtime/coroutine forms and optimize ownership.

## Dependencies
It includes `mlir/Pass/PassBase.td` and relies on pass implementations to provide the declared behavior.

## Integration Points
The generated declarations are included by `Passes.h` and linked into async transform libraries and command-line tools.

## Risks
Command-line pass names are user-facing. Reference-counting pass semantics must match `async::isRefCounted` and runtime op definitions, or ownership bugs can result.

## Test/Build Signals
Generated pass includes, C API files, pass documentation, and lit tests invoking each async pass are expected signals.
