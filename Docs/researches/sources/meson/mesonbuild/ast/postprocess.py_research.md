# Research: sources/meson/mesonbuild/ast/postprocess.py

## Purpose

This file defines post-parse AST visitors that annotate Meson parser nodes with formatting and analysis metadata. The annotations are used by printers, rewrite tools, and introspection logic that need indentation levels, stable node ids, or conditional nesting depth.

## Important APIs/Data Structures

- `AstIndentationGenerator` extends `AstVisitor` and writes `node.level` for nodes based on structural nesting.
- `AstIDGenerator` extends `AstVisitor` and assigns each node an `ast_id` in the form `<NodeClass>#<counter>`.
- `AstConditionLevel` extends `FullAstVisitor` and writes `node.condition_level`, increasing the level inside `foreach`, `if`, and `else` bodies.

## Control Flow

`AstIndentationGenerator` starts at level zero. Its default visitor records the current level, and selected compound nodes temporarily increment the level while visiting child argument lists or blocks. Function/method calls indent their argument lists; arrays and dicts indent contents; foreach and if bodies increment indentation around nested blocks.

`AstIDGenerator` keeps a per-node-class counter. Every visited node gets the next id for its class through `visit_default_func()`.

`AstConditionLevel` uses `FullAstVisitor` to traverse syntax-bearing nodes. `enter_node()` annotates each node with the current condition level. `visit_ForeachClauseNode()`, `visit_IfNode()`, and `visit_ElseNode()` manually visit syntactic tokens and increment `condition_level` only while walking body blocks.

## Dependencies

The file imports `AstVisitor` and `FullAstVisitor` from `ast/visitor.py` and uses parser node types from `mesonbuild.mparser` for type checking. It has no direct dependency on the normal Meson interpreter or backend layers.

## Integration Points

`AstPrinter` in `ast/printer.py` relies on `node.level` for indentation. `IntrospectionInterpreter.func_dependency()` reads `node.condition_level` to mark dependencies as conditional. Rewrite and introspection tooling can use `ast_id` as a stable identifier within one traversal.

## Risks

- These visitors mutate parser nodes by adding attributes; consumers assume these attributes exist after postprocessing.
- Indentation is structural, not a lossless representation of original whitespace.
- Conditional level is manually implemented for control-flow nodes, so new parser node types with conditional semantics need explicit updates.
- `AstIDGenerator` ids are traversal-order dependent and not stable across AST shape changes.

## Test/Build Signals

Signals should come from AST printer/rewrite tests that compare formatting, introspection tests that distinguish conditional dependencies, and any JSON or rewrite output that includes generated node ids. Failures would appear as bad indentation, missing `condition_level`, or unstable/missing `ast_id` attributes.
