# Research: sources/llvm-project/mlir/include/mlir/Dialect/MLProgram/IR/MLProgramOps.td

## Purpose
This TableGen file defines the structural operations of the MLProgram dialect: function-like containers, globals, global load/store operations, graph ordering tokens, and terminators.

## Important APIs/data structures
The local base class is `MLProgram_Op`. Major ops are `FuncOp`, `SubgraphOp`, `GlobalOp`, `GlobalLoadOp`, `GlobalLoadConstOp`, `GlobalLoadGraphOp`, `GlobalStoreOp`, `GlobalStoreGraphOp`, `OutputOp`, `ReturnOp`, and `TokenOp`. Function-like ops implement `FunctionOpInterface`; container ops are symbols; load/store ops implement symbol user behavior; graph load/store ops consume and produce `MLProgram_TokenType`.

## Control flow
`FuncOp` contains an `SSACFG` body terminated by `ml_program.return`; `SubgraphOp` contains a single-block graph region terminated by `ml_program.output`. Global load/store operations reference module-level `GlobalOp` symbols. Graph variants explicitly model evaluation order by consuming variadic tokens and producing a token.

## Dependencies
The file includes MLProgram base, attributes, and types plus call, control-flow, side-effect, function, op assembly, region kind, and symbol interfaces. It relies on generated C++ implementations for custom assembly and verifier hooks.

## Integration points
These ops integrate ML framework program structure with MLIR symbol tables, function calls, and global state. `GlobalOp` can use `ExternAttr` for external values. Load/store memory effects are used by analyses and passes. Token ordering integrates mutable global operations into graph regions.

## Risks
Some correctness is deferred to verifiers or implementations not in this file, including global mutability rules, terminator signature matching, and symbol resolution. `GlobalStoreGraphOp` lists a memory effect annotation on the global operand that should be reviewed against store semantics when debugging side-effect analyses.

## Test/build signals
Signals include TableGen generation, parser/printer tests for custom function/subgraph/global assembly, verifier tests for return/output arity and types, symbol resolution tests for global access, and pass tests for token-ordered global operations.
