# Research: sources/llvm-project/mlir/examples/toy/Ch5/parser/AST.cpp

## Purpose
Implements Chapter 5 AST dumping for `-emit=ast`. This file is byte-identical to the Ch4 AST dumper in the listed subset.

## Important APIs/data structures
Important helpers are `ASTDumper`, `Indent`, `loc()`, and `toy::dump(ModuleAST &)`. It prints every defined expression kind, function prototype, function body, and module.

## Control flow
Dumping starts at `ModuleAST`, recursively traverses functions, prototypes, blocks, and expressions. Expression dispatch uses LLVM `TypeSwitch`, and literal printing recursively emits nested tensor dimensions and scalar values.

## Dependencies
Depends on `toy/AST.h`, LLVM RTTI and printing utilities, and raw streams.

## Integration points
Called by `toyc.cpp` for `-emit=ast`. Its output mirrors the AST nodes created by `Parser.h`.

## Risks
The output is diagnostic and printed to stderr. New AST node kinds require explicit dumper support to avoid generic unknown-node output.

## Test/build signals
Use `toyc-ch5 -emit=ast` on representative source files with declarations, tensors, calls, prints, returns, and binary expressions.
