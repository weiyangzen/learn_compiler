# Research: sources/rust/src/tools/rust-analyzer/crates/ide-assists/src/handlers/fix_visibility.rs

## Purpose

This handler implements the `fix_visibility` quick fix. When code references an item through a module path but that item is not visible from the current module, the assist updates the referenced definition's visibility to `pub(crate)` for same-crate access or `pub` for cross-crate access.

## Important APIs and Data Structures

- `fix_visibility(acc, ctx)` delegates to `add_vis_to_referenced_module_def`.
- `ast::Path`, `PathResolution`, `ScopeDef`, and `ModuleDef` resolve the qualified path and the named item inside the qualifier module.
- `hir::HasVisibility` checks whether the definition is already visible.
- `target_data_for_def` maps supported `hir::ModuleDef` variants back to syntax nodes implementing `ast::HasVisibility`.
- `ast::AnyHasVisibility` abstracts over syntax owners that can hold a visibility modifier.

## Control Flow

The handler finds the path at the cursor, requires a qualifier, resolves that qualifier to a module, then looks up the final segment name in the module scope. It rejects non-module definitions, already-visible definitions, enum variants, builtin types, and macros.

For supported definitions, it retrieves the source syntax, target file, and optional HIR name. It chooses `pub(crate)` when the current module and target module are in the same crate, otherwise `pub`. The edit either replaces an existing visibility node or inserts the new visibility before the first non-whitespace/comment/attribute token. Snippet support can annotate the new visibility.

## Dependencies

The handler depends on HIR database source mapping, module scopes, path resolution, visibility checks, and syntax editing. It uses `FileId` to edit definitions that may reside outside the current file.

## Integration Points

The assist is registered as `AssistId::quick_fix("fix_visibility")`. It uses `builder.add_file_edits(target_file, editor)` so diagnostics in one file can edit the definition file. The label includes the target item name when available, displayed in the current crate edition.

## Risks

The quick fix can widen API visibility more than intended, especially for cross-crate references where it chooses full `pub`. Name lookup is based on the module scope entry matching the path segment, so ambiguous or macro-generated definitions may not be handled. The insertion point must avoid attributes and comments; malformed syntax can make this fragile. Macros are explicitly unsupported.

## Test and Build Signals

Tests cover functions, structs, enums, unions, constants, statics, traits, type aliases, modules, existing public items, unsupported enum variants/builtin-like cases, nested module edits, and cross-file edits. The test harness uses `check_assist` and `check_assist_not_applicable` for expected quick-fix output.
