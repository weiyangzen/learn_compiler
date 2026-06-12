# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/render.rs

## Purpose

`render.rs` is the shared rendering hub for rust-analyzer completion items. It owns the common `RenderContext`, dispatches path and pattern resolutions to specialized renderers, and centralizes relevance, documentation, deprecation, import, type-match, and reference/dereference adjustment logic used by completion item builders.

## Important APIs/Data Structures

- `RenderContext<'a, 'db>` wraps `CompletionContext` plus renderer-local state: `is_private_editable`, optional `LocatedImport`, and doc aliases.
- `render_field` and `render_tuple_field` build field completions, including receiver-qualified field labels and special edits for callable fields.
- `render_type_inference` renders inferred type completions and can insert required return arrows.
- `render_path_resolution`, `render_pattern_resolution`, `render_resolution_with_import`, and `render_resolution_with_import_pat` convert `ScopeDef` values into completion builders.
- `render_expr` renders term-search generated expressions, snippets, documentation, relevance, and required trait imports.
- Helpers such as `res_to_kind`, `scope_def_docs`, `scope_def_is_deprecated`, `compute_type_match`, `compute_ref_match`, and `path_ref_match` define common item metadata and ranking signals.

## Control Flow

The typical path-rendering flow starts with a `RenderContext`, a path or pattern context, a local name, and a `ScopeDef`. Macro, function, and enum-variant path resolutions are delegated to `render_macro`, `render_fn`, or `render_variant_lit`; other symbols go through `render_resolution_simple_`, then receive type-aware details, relevance, module-colon insertion, generic-angle snippets, return-arrow edits, and possible ref-match variants.

Field rendering starts from a field and its type, builds a `CompletionItem`, computes type/name relevance, and either inserts plain field text or a multi-part edit that wraps a receiver and appends call parentheses for callable fields. Type matching compares the expected type against the completion type, with special handling for unit and mutable references.

## Dependencies

The file depends heavily on HIR abstractions (`ScopeDef`, `ModuleDef`, `Type`, `Impl`, `HasAttrs`, `HirDisplay`), `ide_db` completion/import/documentation utilities, syntax ranges and AST nodes, and local completion modules such as `context`, `item`, and specialized `render::*` submodules.

## Integration Points

This module is the integration layer between completion collection and final `CompletionItem` construction. Completion producers call these functions with HIR resolutions, import candidates, and syntactic contexts. The returned `Builder`/`CompletionItem` values are later filtered, sorted, resolved for imports, and displayed to clients.

## Risks

- Relevance helpers affect global completion ordering; small changes can reorder many unrelated tests.
- Reference/dereference edits depend on original AST ranges and expected type inference, so macro-expanded or empty-path contexts are fragile.
- Import alias handling in `get_import_name` is explicitly a workaround and may misrepresent aliased imports.
- Deprecation propagation for assoc items and enum variants must stay aligned with rustc behavior.
- Generic angle bracket and module `::` insertion are gated by subtle path-context and config combinations.

## Test/Build Signals

Inline tests in this file cover relevance scoring, auto-import relevance, local inherent impl ranking, raw identifiers, ref/deref completions, callable fields, and deprecation display. Broader validation comes from `ide-completion` tests via helpers in `tests.rs`, especially `check`, `check_edit`, and relevance-specific helpers.
