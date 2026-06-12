# Research: sources/llvm-project/mlir/include/mlir/Tools/PDLL/Parser/Parser.h

## Purpose

`Parser.h` declares the public PDLL parser entry point for building an AST module from an LLVM source manager.

## Important APIs and Data Structures

- `parsePDLLAST(ast::Context &, llvm::SourceMgr &, bool enableDocumentation, CodeCompleteContext *)` returns `FailureOr<ast::Module *>`.
- `enableDocumentation` asks the parser to attach documentation comments where possible.
- `CodeCompleteContext` integrates completion callbacks and may intentionally cause failure after signaling completion.

## Control Flow

Callers seed `SourceMgr` with the main PDLL file, create an AST context, and call `parsePDLLAST`. The parser reads the main file, builds AST nodes into the context, optionally records documentation, and returns a module pointer on success.

## Dependencies

The header depends on MLIR support aliases, standard memory, LLVM `SourceMgr`, PDLL `CodeCompleteContext`, and AST context/module declarations.

## Integration Points

The returned `ast::Module` is consumed by PDLL MLIR/C++ codegen. LSP tooling passes a completion context. ODS metadata is not exposed in this signature but is part of the AST context ecosystem used by the parser implementation.

## Risks

The returned AST pointer is owned by `ast::Context`; callers must preserve context lifetime. Completion-triggered failure is not necessarily a parse error. Documentation mode can alter AST metadata and should be tested separately from normal parsing.

## Test and Build Signals

Signals include parser unit/FileCheck tests, diagnostics for invalid PDLL, documentation extraction tests, code-completion parser tests, and downstream codegen tests consuming parsed modules.
