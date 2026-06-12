# Research: sources/sparse/ast-inspect.c

## Purpose
This file lazily expands sparse symbols, statements, expressions, and pointer lists into `AstNode` children for the GTK AST viewer.

## Important APIs/data structures
Public functions are `inspect_symbol`, `inspect_symbol_list`, `inspect_statement`, `inspect_statement_list`, `inspect_expression`, and `inspect_expression_list`. Helper name tables map statement, symbol, and expression enums to display strings.

## Control flow
Each inspector reads `node->ptr`, appends type text to `node->text`, and uses `ast_append_child` to attach expandable child nodes. Lists are traversed with sparse `FOR_EACH_PTR` macros and converted to indexed children.

## Dependencies
It depends on sparse AST types from `token.h`, `parse.h`, `symbol.h`, and `expression.h`, and on GTK-backed `AstNode` helpers from `ast-inspect.h`/`ast-model.h`.

## Integration points
`ast-model.c` calls inspector callbacks lazily when tree rows are queried, and `ast-view.c` seeds the root node with `inspect_symbol_list`.

## Risks
Enum lookup arrays assume enum values are in range; unexpected values can index outside the table before the null fallback. The file traverses selected AST fields only, so the viewer is partial.

## Test/build signals
The `test-inspect` optional GTK program is the main build signal. Runtime expansion in the tree view validates pointer-list traversal and node callbacks.
