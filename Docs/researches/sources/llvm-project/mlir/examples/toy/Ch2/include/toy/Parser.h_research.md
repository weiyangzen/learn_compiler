# Research: sources/llvm-project/mlir/examples/toy/Ch2/include/toy/Parser.h

## Purpose
Provides the header-only recursive descent parser for the Toy language in Ch2. It consumes tokens from `toy::Lexer` and produces the AST classes declared in `toy/AST.h`, covering function definitions, blocks, declarations, returns, literals, calls, builtin `print`, and binary expressions.

## Important APIs/Data Structures
- `toy::Parser` owns a reference to a lexer and exposes `parseModule()` as the top-level API.
- Parsing helpers include `parseDefinition`, `parsePrototype`, `parseBlock`, `parseDeclaration`, `parseReturn`, `parseExpression`, `parseBinOpRHS`, `parsePrimary`, and literal/call-specific routines.
- The parser constructs `ModuleAST`, `FunctionAST`, `PrototypeAST`, `ExprASTList`, `VarDeclExprAST`, `ReturnExprAST`, `LiteralExprAST`, `NumberExprAST`, `VariableExprAST`, `BinaryExprAST`, `CallExprAST`, and `PrintExprAST` nodes.
- `parseType()` fills `VarType::shape`; tensor literals compute nested dimensions and reject ragged lists.
- `parseError<R>()` centralizes diagnostic printing with lexer line/column information.

## Control Flow
`parseModule()` primes the lexer, repeatedly parses `def` function definitions, and requires EOF after the final function. Function parsing reads a prototype followed by a brace-delimited block. Blocks dispatch statements by leading token: `var` declarations, `return` statements, or general expressions. Expressions are parsed as primary expressions followed by precedence-climbing binary RHS parsing, where `*` binds tighter than `+` and `-`.

## Dependencies
Depends on the Toy AST and lexer headers plus LLVM support utilities such as `STLExtras`, `StringExtras`, `raw_ostream`, and LLVM RTTI helpers used through AST node construction and diagnostics.

## Integration Points
This parser is called by the chapter `toyc.cpp` driver after constructing a `LexerBuffer` over an input file. Its output feeds the AST dumper in Ch1 and, in later chapters, MLIR generation. The parser deliberately performs little semantic validation, so later stages own variable resolution, callee validation, and type/shape enforcement.

## Risks
The parser accepts undeclared variables and unknown user functions by design, so malformed programs may fail only during MLIR generation or verification. `parseDeclaration()` assumes `=` is present through `consume`, making malformed declarations assert in debug builds rather than producing a graceful parse error. Numeric dimensions are read from doubles and pushed into `int64_t`, so non-integral shape syntax is not explicitly rejected here.

## Test/Build Signals
Useful signals are `toyc-ch2 -emit=ast <file.toy>` for parser and dumper behavior and, for MLIR-enabled chapters, `toyc-ch2 -emit=mlir <file.toy>` to exercise the parser as part of the full front end. Parser failures print `Parse error (line, col)` diagnostics to stderr.
