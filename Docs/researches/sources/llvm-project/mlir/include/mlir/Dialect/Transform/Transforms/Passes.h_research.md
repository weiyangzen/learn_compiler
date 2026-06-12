# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/Transforms/Passes.h

## Purpose
Provides C++ entry points and registration declarations for Transform dialect passes.

## Important APIs/data structures
Includes `TransformDialect.h` and `Pass.h`, then includes generated `Passes.h.inc` twice with `GEN_PASS_DECL` and `GEN_PASS_REGISTRATION`.

## Control flow
No pass logic is implemented here. The generated include supplies factory declarations and registration functions for passes declared in `Passes.td`.

## Dependencies
Depends on generated pass include output from the transforms CMake target and MLIR pass infrastructure.

## Integration points
Tools and libraries include this header to create or register Transform dialect passes such as the interpreter pass and static use checker.

## Risks
Generated include macros must be defined before inclusion and not leak unintended declarations. Consumers need generated headers available before compilation.

## Test/build signals
Successful compilation of tools including `Passes.h` and pass pipeline registration tests validate this header.
