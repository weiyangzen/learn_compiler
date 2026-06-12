# Research: sources/llvm-project/mlir/include/mlir/Dialect/MLProgram/Transforms/Passes.h

## Purpose
This header is the public C++ entry point for MLProgram transform pass declarations and pass registration.

## Important APIs/data structures
It includes `FuncOps.h`, `BuiltinOps.h`, and `Pass.h`, then uses generated `Passes.h.inc` twice: once with `GEN_PASS_DECL` and once with `GEN_PASS_REGISTRATION`.

## Control flow
The header has preprocessor-driven control flow. Including it makes generated pass factory declarations and registration functions visible inside `mlir::ml_program`.

## Dependencies
Dependencies include the generated pass include from `Passes.td`, MLIR pass infrastructure, builtin op definitions, and func dialect ops. The generated include is produced by the transform CMake file.

## Integration points
Pass pipelines include this header to construct or register MLProgram passes. It bridges declarative pass definitions in TableGen to C++ pass manager code.

## Risks
Generated include macros must match MLIR pass TableGen conventions. If new pass definitions require extra dependent dialect includes, this header or implementation files may need updates.

## Test/build signals
Compilation of pass registration and pipeline code validates this header. Running `mlir-opt --help` or pass registry tests can confirm generated pass registration is visible.
