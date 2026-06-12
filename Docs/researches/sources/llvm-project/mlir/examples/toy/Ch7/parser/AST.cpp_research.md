# Research: sources/llvm-project/mlir/examples/toy/Ch7/parser/AST.cpp

## Purpose
Implements the chapter 7 AST dumper for Toy. It extends earlier dumping support with struct literals, named types, and top-level struct records.

## Important APIs/Data Structures
Uses `ASTDumper`, `Indent`, and `loc`. Handles all expression subclasses including `StructLiteralExprAST`, all function nodes, `StructAST`, and `ModuleAST` records.

## Control Flow
`toy::dump` starts at the module. `ASTDumper::dump(ExprAST *)` dispatches through `llvm::TypeSwitch`; module dumping distinguishes function and struct records. Struct literal dumping recursively prints contained values, and struct definition dumping prints member declarations.

## Dependencies
Depends on `toy/AST.h`, LLVM `TypeSwitch`, casting, `interleaveComma`, `Twine`, and `raw_ostream`.

## Integration Points
Called by `toyc-ch7 -emit=ast`. Its output is useful for validating parser behavior before MLIR generation.

## Risks
The struct literal printer emits nested dumps inline after a label, which can be less regular than tensor literal formatting. New AST record or expression kinds require dumper updates or they appear as unknown.

## Test/Build Signals
AST golden tests for struct definitions, struct literals, named typed variables, function parameters, and field access are the best signals. Compile failures catch AST API drift.
