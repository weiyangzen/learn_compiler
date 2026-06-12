# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/change_visibility.rs

## Purpose
This handler adds `pub(crate)` visibility to eligible items/fields or toggles existing visibility between `pub` and `pub(crate)`.

## Important APIs/Data Structures
- `change_visibility(acc, ctx)` dispatches to `change_vis` when the cursor is on an existing `ast::Visibility`, otherwise to `add_vis`.
- `add_vis` handles item keywords, record fields by name, and tuple fields.
- `can_add(node)` restricts visibility insertion to legal top-level/module items and inherent impl associated items.
- `check_is_not_variant` prevents adding field visibility inside enum variants.
- `vis_offset` provides the insertion offset for visibility text.

## Control Flow
The handler first checks if the cursor is on a visibility node. Existing `pub` becomes `pub(crate)`, and existing `pub(crate)` becomes `pub`. Otherwise it searches for item keywords such as `fn`, `struct`, `mod`, `use`, or `macro`, verifies the parent node can accept visibility and lacks one already, and inserts `pub(crate) `. If the cursor is on a record or tuple field, it verifies the field is not an enum variant and has no existing visibility before inserting.

## Dependencies
The file depends on the `syntax` AST, token kinds, and local assist utilities. No semantic database queries are needed; applicability is syntactic.

## Integration Points
The assist registers `refactor_rewrite("change_visibility")` edits through the normal `Assists` interface. It integrates with the syntax model for items, fields, associated item lists, source files, and modules.

## Risks
Eligibility is intentionally conservative and syntax-kind based. Associated items in trait impls and nested function items are rejected, while inherent impl items are allowed. Field-name matching is required to avoid false positives when the cursor is on a type/name descendant. Future syntax forms with visibility may need updates to `LEGAL` and keyword matching.

## Test/Build Signals
Tests cover adding visibility to functions, modules, structs, traits, macros, uses, constants, statics, type aliases, record and tuple fields; toggling existing visibility; target ranges; enum variant rejection; trait impl rejection; and local item rejection. A coverage marker checks a record-field false-positive path.
