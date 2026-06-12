# Research: sources/llvm-project/mlir/lib/Tools/PDLL/Parser/Parser.cpp

## Purpose
This file implements the PDLL AST parser entry point `mlir::pdll::parsePDLLAST`. It turns a `llvm::SourceMgr` token stream into PDLL AST nodes, imports ODS/TableGen metadata from includes, validates many semantic constraints while parsing, and drives code-completion callbacks when the lexer reaches completion tokens.

## Important APIs/data structures
The central data structure is the private `Parser` class. It owns an `ast::Context`, `Lexer`, current `Token`, current `ast::DeclScope`, cached PDLL types, a `ParserContext`, an anonymous declaration counter, and an optional `CodeCompleteContext`.

Important parser context enums are `ParserContext` (`Global`, `Constraint`, `PatternMatch`, `Rewrite`) and `OpResultTypeContext` (`Explicit`, `Replacement`, `Interface`). These contexts enforce where rewrites, constraints, operation expressions, and inferred result types are valid.

The parser creates AST declarations and nodes such as `ast::Module`, `ast::PatternDecl`, `ast::UserConstraintDecl`, `ast::UserRewriteDecl`, `ast::VariableDecl`, `ast::OperationExpr`, `ast::TupleExpr`, `ast::CallExpr`, `ast::EraseStmt`, `ast::ReplaceStmt`, and `ast::RewriteStmt`. It also creates ODS-backed native constraint declarations from `tblgen::Constraint`, `tblgen::Operator`, `tblgen::Attribute`, and `tblgen::TypeConstraint`.

## Control Flow
`parsePDLLAST` constructs `Parser` and calls `parseModule`. Module parsing pushes a root declaration scope, loops over directives and top-level declarations, and produces an `ast::Module`.

Directive parsing currently handles `#include`. `.pdll` includes are pushed through the lexer and parsed into the same module body. `.td` includes are parsed with TableGen, processed into `ods::Context`, and their buffers are transferred back into the main source manager so diagnostics and AST locations can refer directly to included source.

Top-level parsing dispatches on `Constraint`, `Pattern`, and `Rewrite`. Constraint and rewrite parsing share signature/body infrastructure, then diverge through `ParserContext` checks and AST constructors. Pattern parsing accepts metadata such as `benefit(...)` and `recursion`, parses either lambda or compound bodies, and requires a terminal operation rewrite statement.

Expression parsing handles inline variables, attributes, types, operations, tuples, calls, member access, negation, and inline constraint/rewrite lambdas. Creation routines perform type conversion and semantic checks before building nodes.

## Dependencies
The file depends on PDLL AST, lexer, ODS context, code completion interfaces, MLIR TableGen wrappers, LLVM `SourceMgr`, `RecordKeeper`, diagnostics, and support utilities such as `SaveAndRestore`, `TypeSwitch`, and `formatv`.

## Integration Points
It is the parser implementation behind PDLL tooling and PDLL language-server features. It integrates with the ODS context for operation/attribute/type knowledge, with TableGen includes for imported constraints, with `CodeCompleteContext` for editor completions, and with downstream PDLL code generation through the AST it builds.

## Risks
Much semantic validation happens during parsing, so parser context mistakes can reject valid PDLL or allow invalid rewrite/constraint constructs. Include handling crosses source managers and virtual file-system state. ODS-derived behavior is heuristic when definitions are missing, especially operation result inference warnings. Tuple-to-range conversion is intentionally limited to rewrite contexts.

## Test/build signals
Useful signals include PDLL parser tests, PDLL code-completion tests, TableGen include tests, diagnostics tests for invalid declarations and operation signatures, and build coverage for the `MLIRPDLLParser` library. Changes here should also exercise `.pdll` and `.td` include paths plus ODS-backed operand/result validation.
