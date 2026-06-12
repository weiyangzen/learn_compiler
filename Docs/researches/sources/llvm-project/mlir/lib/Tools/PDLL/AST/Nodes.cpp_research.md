# Research: sources/llvm-project/mlir/lib/Tools/PDLL/AST/Nodes.cpp

## Purpose
This file implements allocation, construction, traversal, and selected helpers for PDLL AST nodes.

## Important APIs/data structures
Important APIs include `Name::create`, `Node::walk`, `DeclScope::add`, `DeclScope::lookup`, and many static `create` methods for statements, expressions, constraints, declarations, and modules. Nodes are arena-allocated from `ast::Context`; variable-sized nodes use LLVM trailing-object allocation patterns.

## Control Flow
`Node::walk` uses a private `NodeVisitor` with a visited set to avoid revisiting shared nodes. The visitor dispatches with `TypeSwitch` and recursively visits children. Creation functions allocate raw storage from the context allocator, placement-new the node, and copy child arrays or strings into context-owned memory. Declaration scopes add named declarations and recursively fall back to parent scopes on lookup.

## Dependencies
The file depends on AST node and context headers, ODS operation metadata through operation expressions, LLVM pointer sets, `TypeSwitch`, and optional values.

## Integration Points
The PDLL parser constructs these nodes; AST printers and generators consume them. Operation expressions carry optional ODS operation pointers used later by code generation for typed operation/result handling.

## Risks
Arena allocation means node lifetime is tied to the context. Several invariants are asserted, including unique names within a scope and matching native input type counts. The visible duplicated `StringRef value) {` line in `AttributeExpr::create` is a build-risk signal in this snapshot. New node kinds require visitor/printer/codegen updates.

## Test/build signals
Build signal is compilation of `MLIRPDLLAST`. Functional tests should exercise AST construction for statements, expressions, constraints, callables, scoped lookup, walking shared nodes, and module creation.
