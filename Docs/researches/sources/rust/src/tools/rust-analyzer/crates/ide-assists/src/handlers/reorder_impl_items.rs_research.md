# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/reorder_impl_items.rs

## Purpose
Implements `reorder_impl_items`, which reorders items inside an `impl Trait for Type` block to match the associated item order in the trait definition.

## Important APIs/data structures
- `reorder_impl_items(acc, ctx)` is the assist entry point.
- `compute_item_ranks(path, ctx)` maps trait associated item names to declaration indexes.
- `trait_definition(path, sema)` resolves an AST trait path to `hir::Trait`.
- Syntax types include `ast::Impl`, `ast::AssocItem`, and `HasName`.
- `FxHashMap<String, usize>` stores trait item ranks.
- `itertools::Itertools::sorted_by_key` computes sorted impl items.

## Control flow
1. Finds an `ast::Impl` at the cursor and its associated item list.
2. Chooses a parent edit root from the covering element.
3. Rejects if the cursor is inside the assoc item list; the assist is intended from the impl header/range.
4. Collects impl assoc items and resolves the trait path from `impl Trait for Type`.
5. Computes trait item ranks from HIR trait items.
6. Sorts impl assoc items by matching name rank, leaving unknowns at the end.
7. Rejects if current order already equals sorted order.
8. Registers a rewrite assist that pairwise replaces old assoc item syntax with sorted item syntax.

## Dependencies
- Depends on HIR path resolution for trait definitions.
- Depends on trait item names as stable ordering keys.
- Uses syntax replacement and sorting utilities.

## Integration points
- Registered as `AssistId::refactor_rewrite("reorder_impl_items")`.
- Works with trait impls and intentionally not inherent impls.
- Provides a source organization assist that complements trait implementation generation assists.

## Risks
- Cursor gating rejects usage inside item bodies to avoid disrupting active edits, but this may limit discoverability.
- Unknown items, macro calls, or items not present in the trait sort to the end.
- Pairwise item replacement can move comments/trivia attached to items with the item syntax; detached comments may not follow.
- Trait item resolution must be current; unresolved paths disable the assist.

## Test/build signals
- Tests cover sorted rejection, function/type/const ordering, missing or extra items, macro calls, raw identifiers, and cursor-position gating.
- Coverage markers record sorted and editing-inside-assoc-items paths.
