# Research: sources/llvm-project/mlir/include/mlir/Dialect/MLProgram/IR/MLProgramTypes.td

## Purpose
This TableGen file defines MLProgram dialect types. Its current concrete type is the token type used to order side-effecting operations in graph regions.

## Important APIs/data structures
`MLProgram_Type` is the local typedef base class parameterized by dialect, name, traits, and base C++ class. `MLProgram_TokenType` has summary text and mnemonic `token`.

## Control flow
TableGen includes generic attr/type support and the MLProgram dialect base, declares the local base type class, and defines the token type. Generated C++ declarations and definitions are produced by CMake TableGen rules.

## Dependencies
Dependencies include `AttrTypeBase.td` and `MLProgramBase.td`. The generated type depends on default type parser/printer behavior enabled by the dialect base.

## Integration points
The token type is referenced by `MLProgramOps.td` for `TokenOp`, `GlobalLoadGraphOp`, and `GlobalStoreGraphOp`. It encodes explicit execution ordering in graph regions.

## Risks
The type is intentionally structural and has no parameters, so future extensions requiring payload or ordering domains would need a compatible new type or a breaking change. Incorrect parser/printer generation would affect all textual graph-token IR.

## Test/build signals
Signals include TableGen typedef generation, compilation of ops using `MLProgram_TokenType`, and IR parser/printer tests containing `!ml_program.token`.
