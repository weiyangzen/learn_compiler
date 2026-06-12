# Research: sources/llvm-project/mlir/include/mlir/Tools/PDLL/AST/Nodes.h

## Purpose

`Nodes.h` declares the PDLL abstract syntax tree node hierarchy. It models source names, declaration scopes, statements, expressions, constraints, variables, patterns, user callables, and modules for the PDLL frontend.

## Important APIs and Data Structures

- `Name` stores an interned source spelling plus `SMRange`.
- `DeclScope` owns name-to-`Decl *` visibility maps with parent lookup.
- `Node` carries `TypeID`, source range, `print`, and preorder `walk`.
- Statement nodes include `CompoundStmt`, `LetStmt`, `EraseStmt`, `ReplaceStmt`, `RewriteStmt`, and `ReturnStmt`.
- Expression nodes include `AttributeExpr`, `CallExpr`, `DeclRefExpr`, `MemberAccessExpr`, `OperationExpr`, `RangeExpr`, `TupleExpr`, and `TypeExpr`.
- Declaration nodes include core constraint declarations, `UserConstraintDecl`, `NamedAttributeDecl`, `OpNameDecl`, `PatternDecl`, `UserRewriteDecl`, `CallableDecl`, `VariableDecl`, and `Module`.
- Many variable-length nodes use `llvm::TrailingObjects` for compact child arrays.

## Control Flow

The parser allocates nodes through static `create` methods in an AST `Context`, attaches source locations, and builds a tree rooted at `Module`. Scope lookup proceeds from the active `DeclScope` through parents. Codegen and diagnostics traverse with `Node::walk`, use LLVM casting through `TypeID`, and inspect declarations or expression types to lower patterns and rewrites.

## Dependencies

This header depends on `Types.h`, MLIR support aliases, LLVM `StringMap`, `StringRef`, `SMLoc`, `SourceMgr`, `TrailingObjects`, and optional values. It forward-declares PDLL AST context and ODS operation integration points.

## Integration Points

`Parser.h` produces `ast::Module *` values containing these nodes. `CodeGen/MLIRGen.h` and `CodeGen/CPPGen.h` consume modules and callables. ODS-backed operation references appear through `OperationExpr`, `OpNameDecl`, `OpConstraintDecl`, and `OperationType`.

## Risks

Trailing-object counts must match allocations exactly. `DeclScope` stores raw `Decl *` and relies on context lifetime. Type predicates depend on complete `classof` lists, so adding a node requires updating the deferred casts. `PatternDecl::getRootRewriteStmt` assumes the last pattern body child is an `OpRewriteStmt`.

## Test and Build Signals

Useful signals are successful PDLL parser/codegen builds, AST print/walk tests, parser diagnostics with accurate ranges, code completion over member/operation nodes, and PDLL pattern tests that cover constraints, rewrites, replacement arrays, tuple/range expressions, and operation attributes.
