# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/move_bounds.rs

## Purpose
This handler implements `move_bounds_to_where_clause`, moving inline generic bounds from a generic parameter list into a `where` clause. It supports type and lifetime bounds across functions, traits, impls, enums, structs, and type aliases.

## Important APIs/Data Structures
- `move_bounds_to_where_clause(acc, ctx)` is the assist entry point.
- `build_predicate` converts a type or lifetime generic parameter with bounds into an `ast::WherePred`.
- `HasTypeBounds` abstracts over type and lifetime parameters when removing inline bound lists.
- `GetOrCreateWhereClause` appends generated predicates to an existing or newly created where clause.
- `Removable` deletes the original inline type-bound list.

## Control Flow
The assist finds a generic parameter list at the cursor and first checks whether any type or lifetime parameter has a bound list; const params are ignored. If no movable bounds exist, it returns `None`.

When invoked, it creates a syntax editor anchored at the parent item. It builds where predicates for every bounded type or lifetime generic parameter. It then matches the parent node type and calls the appropriate `get_or_create_where_clause` implementation to insert those predicates. Finally, it iterates the generic parameters again and removes the original inline bound lists from type and lifetime params.

## Dependencies
The file depends on syntax AST generic parameter APIs, syntax factory construction for where predicates, AST matching, where-clause editing helpers, and removable syntax utilities. It also uses `either` to represent type targets versus lifetime targets.

## Integration Points
The assist uses `AssistId::refactor_rewrite("move_bounds_to_where_clause")`. It plugs into shared syntax-editor support for adding where clauses across multiple item kinds, which keeps insertion placement item-specific.

## Risks
The assist moves all bounds in the selected generic parameter list, not only the parameter under the cursor. Const generics are skipped. Formatting around newly created where clauses is delegated to helper traits, while removal of inline bounds is syntax-based and may be sensitive to comments embedded inside bounds.

## Test/Build Signals
Tests cover moving bounds on functions and other supported item kinds, preserving existing where clauses, lifetime bounds, multiple parameters, rejection when no bounds exist, and const parameter behavior.
