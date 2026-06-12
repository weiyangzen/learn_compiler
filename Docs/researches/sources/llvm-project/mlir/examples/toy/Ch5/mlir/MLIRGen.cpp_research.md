# Research: sources/llvm-project/mlir/examples/toy/Ch5/mlir/MLIRGen.cpp

## Purpose
Converts Chapter 5 Toy AST modules into Toy dialect MLIR modules. The emitted high-level IR is intended for inlining, shape inference, canonicalization, and affine lowering.

## Important APIs/data structures
The central class is `MLIRGenImpl`, exposed via `toy::mlirGen`. Important state includes `ModuleOp theModule`, `OpBuilder builder`, and `ScopedHashTable<StringRef, Value> symbolTable`. It emits Toy ops for functions, constants, binary math, reshapes, calls, transpose, print, and return.

## Control flow
Generation starts at the module, emits each function, then verifies. Function emission creates a scoped symbol table, builds a `toy.func`, declares arguments, emits body expressions, inserts implicit return if needed, adjusts function result type for value returns, and marks non-main functions private. Expression emission recursively generates operands and dispatches by AST kind.

## Dependencies
Depends on Toy AST, Lexer locations, Dialect ops, MLIR builders/builtin ops/types/context/verifier/diagnostics, and LLVM RTTI/scoped hash table helpers.

## Integration points
Called by `toyc.cpp` for Toy source input. Its unranked tensor-heavy output is refined by `ShapeInferencePass.cpp`, simplified by `ToyCombine.cpp`, and lowered by `LowerToAffineLoops.cpp`.

## Risks
Subtraction is parsed but not code-generated. Duplicate variable declarations return null without an explicit diagnostic. Print generation has a branch that returns success on failed argument generation, which can hide an error. Return statements terminate body generation immediately.

## Test/build signals
Use `toyc-ch5 -emit=mlir`, `-emit=mlir -opt`, and `-emit=mlir-affine` over scalar constants, tensor literals, declared shapes, binary ops, calls, transpose, print, and returns.
