# Research: sources/llvm-project/mlir/include/mlir/Dialect/MLProgram/Transforms/Passes.td

## Purpose
This TableGen file defines MLProgram transform passes. It currently declares the global pipeline optimization pass.

## Important APIs/data structures
The central record is `MLProgramPipelineGlobalsPass : Pass<"mlprogram-pipeline-globals", "ModuleOp">`. It provides summary and description metadata used to generate C++ declarations, C API hooks, registration, and documentation.

## Control flow
The pass is defined declaratively. Generated code later exposes constructors and registration; the actual optimization implementation is outside this file. The pass operates at `ModuleOp` scope so it can reason about globals across nested regions and calls.

## Dependencies
The file depends on MLIR `PassBase.td`. Generated consumers depend on the transform CMake rules and `Passes.h`.

## Integration points
The pass integrates with MLProgram global load/store optimization. Its description states it optimizes write-write and write-read sets and is designed for nested regions and function calls.

## Risks
The pass contract is broad for a single declarative record. Implementation must preserve global side effects, call boundaries, and nested region behavior. Tests should guard against incorrectly eliminating necessary global reads or stores.

## Test/build signals
TableGen pass generation validates syntax. Functional pass tests should cover repeated stores, store-to-load forwarding, nested regions, calls, mutable globals, and externally resolved globals.
