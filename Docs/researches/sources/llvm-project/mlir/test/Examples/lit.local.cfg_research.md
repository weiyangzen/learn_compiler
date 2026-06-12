# Research: sources/llvm-project/mlir/test/Examples/lit.local.cfg

## Purpose
This lit config disables the MLIR examples test tree when examples are not built.

## Important APIs/Data Structures
It reads `config.build_examples` and sets `config.unsupported`.

## Control Flow
If `config.build_examples` is false, lit marks this directory and children unsupported.

## Dependencies
The value comes from CMake configuration, typically `LLVM_BUILD_EXAMPLES`.

## Integration Points
It gates Toy, standalone, and other examples so tests do not reference binaries or support files that were not built.

## Risks
When examples are disabled, all nested example tests are skipped even if a subset could run without built example tools.

## Test/Build Signals
Lit runs the examples tree only when `build_examples` is true.
