# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/sort_items.rs

## Purpose
This handler sorts selected item members alphabetically. It supports record fields in structs, unions, and record enum variants; enum variants; and methods inside trait or impl associated item lists.

## Important APIs/Data Structures
The entry point is `sort_items(acc, ctx)`. Helper functions are `add_sort_field_list_assist`, `add_sort_methods_assist`, `add_sort_fields_assist`, `add_sort_variants_assist`, and `sort_by_name`. The local `AddRewrite` trait abstracts replacing old AST nodes with sorted nodes. It uses `ast::Struct`, `ast::Union`, `ast::Variant`, `ast::Enum`, `ast::Trait`, `ast::Impl`, `ast::RecordFieldList`, `HasName`, and `utils::get_methods`.

## Control Flow
The assist requires a non-empty selection. It probes for the most specific sortable node at the cursor, with record enum variant field lists checked before the enclosing enum. For methods, it rejects selections intersecting actual associated items, then gathers methods only, sorts by name, and compares the sorted list with the original. For fields and variants, it gathers the list, sorts it, and rejects already sorted or empty/single lists. The edit replaces each original node with the corresponding sorted node.

## Dependencies
The file depends on `itertools::Itertools::sorted_by`, syntax AST names, and local method extraction via `get_methods`. It uses plain `Ord::cmp` over name strings, with fallback ordering for missing names.

## Integration Points
The assist registers as `sort_items` and edits the syntax node containing the sortable list. It integrates with rust-analyzer selection handling: unlike many cursor-only assists, it intentionally requires a range selection to avoid surprising rewrites.

## Risks
Only methods are sorted inside traits/impls; associated consts and types are ignored by `get_methods`, and selection intersecting items makes the assist inapplicable. Replacing nodes pairwise preserves trivia attached to each node but can move comments with their original item, which may or may not match user intent. Sorting by string is deterministic but not locale-aware and does not account for visibility or semantic grouping.

## Test/Build Signals
Tests cover not-applicable empty selections, selections inside function bodies or associated items, empty and sorted lists, trait/impl method sorting, struct/union field sorting, enum variant sorting, generic/lifetime fields, differing name lengths, and record fields in enum variants.
