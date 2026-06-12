# Research: sources/llvm-project/mlir/examples/toy/Ch3/include/toy/AST.h

## Purpose
Declares the Toy AST model used by Ch3. The tree is intentionally simple and ownership-oriented, representing parsed Toy modules, functions, statements, and expressions before MLIR lowering.

## Important APIs/Data Structures
- `VarType` stores optional tensor shape information as `std::vector<int64_t>`.
- `ExprAST` is the polymorphic base with `ExprASTKind` and `Location`.
- Expression subclasses model numbers, tensor literals, variables, variable declarations, returns, binary operators, calls, and builtin print.
- `ExprASTList` is a vector of `std::unique_ptr<ExprAST>` for block bodies.
- `PrototypeAST`, `FunctionAST`, and `ModuleAST` represent function signatures, definitions, and the compilation unit.
- `dump(ModuleAST &)` is declared for the AST printer implementation.

## Control Flow
The parser constructs these nodes bottom-up as it recognizes grammar productions. Later consumers traverse through getters and LLVM RTTI (`classof`, `isa`, `cast`, `dyn_cast`) to dump the AST or generate MLIR. Ownership moves upward through `std::unique_ptr`, while `ModuleAST` owns functions by value.

## Dependencies
Depends on `toy/Lexer.h` for `Location`, LLVM `ArrayRef`, `StringRef`, and casting support, plus standard containers, optional, utility, and unique ownership.

## Integration Points
`Parser.h` constructs these classes, `parser/AST.cpp` prints them, and MLIR-enabled chapters use them as the source for `mlir/MLIRGen.cpp`. The `VarType` shape and literal dimensions directly influence generated tensor types and reshape operations.

## Risks
The AST stores variable and callee references as strings without semantic binding, so undeclared names remain possible until later stages. Many getters return non-const pointers or `ArrayRef` views over owned vectors, so consumers must not outlive the AST. `ReturnExprAST` wraps a `unique_ptr` in `std::optional`, making optional return payload handling slightly more complex.

## Test/Build Signals
Successful compilation of parser, AST dumper, and MLIR generator is the main build signal. Runtime signals include AST dumps preserving node kinds and locations, and MLIR generation correctly interpreting literal dimensions and declared shapes.
