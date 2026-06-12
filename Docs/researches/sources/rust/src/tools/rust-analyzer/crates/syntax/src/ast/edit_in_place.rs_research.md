# Research: sources/rust/src/tools/rust-analyzer/crates/syntax/src/ast/edit_in_place.rs

## Purpose
This file provides structural AST editing helpers that operate through mutable syntax-tree editing primitives (`ted`) or through `SyntaxEditor` variants for selected operations.

## Important APIs/Data Structures
Important APIs include `GenericParamList::to_generic_args`, the `Removable` trait, `UseTree::remove_recursive`, `UseTree::get_or_create_use_tree_list`, `UseTree::split_prefix`, `UseTree::split_prefix_with_editor`, `UseTree::wrap_in_tree_list`, `UseTreeList::add_use_tree`, `Impl::get_or_create_assoc_item_list`, and `RecordExprField::replace_expr`.

## Control Flow
Generic parameter conversion maps lifetime, type, and const params into corresponding generic arguments, with const params represented as type args for name-only syntax. Use-tree removal deletes separators toward the next or previous neighboring use tree before deleting the tree itself. Recursive use-tree removal climbs through empty `UseTreeList` or full `Use` parents to remove now-empty constructs. Prefix splitting detaches a path prefix and wraps the remaining suffix in a nested use-tree list.

## Dependencies
The file depends on `parser::T`, AST maker APIs, `SyntaxFactory`, `SyntaxEditor`, syntax navigation helpers in `algo`, `Direction`, and the `ted` tree-editing module.

## Integration Points
This file is used by assists and refactors that manipulate imports, impl blocks, record fields, and generic arguments. The editor-based variants integrate with newer `SyntaxEditor` workflows, while `ted`-based variants operate on clone-for-update syntax.

## Risks
Use-tree editing has many formatting and separator edge cases, especially when removing the first or last item or collapsing empty nested braces. `split_prefix` aborts on syntax errors in path segments but otherwise mutates in several steps, so callers need updateable syntax nodes. `RecordExprField::replace_expr` treats shorthand fields specially and must preserve the field name while replacing the expression.

## Test/Build Signals
There are no inline tests in this file. Signals come from import assist/refactor tests, record-expression edit tests, and compilation against `ted`, `SyntaxEditor`, and AST maker APIs.
