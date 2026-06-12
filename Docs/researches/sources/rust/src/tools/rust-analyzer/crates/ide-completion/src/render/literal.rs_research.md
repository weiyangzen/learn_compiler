# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/render/literal.rs

## Purpose

`render/literal.rs` renders enum variant and struct literal completions. It turns tuple, record, and unit constructors into labels, snippets, detail strings, relevance metadata, and optional import-aware qualified insertions.

## Important APIs/Data Structures

- `render_variant_lit` renders an `hir::EnumVariant`.
- `render_struct_literal` renders an `hir::Struct`.
- Private `Variant` abstracts over `Struct` and `EnumVariant`.
- Shared helpers from `render::variant` provide `RenderedLiteral`, field visibility filtering, and label/lookup formatting.

## Control Flow

The public entry points resolve the display name and call private `render`. That helper checks whether constructor parens/braces should be added for the current `PathCompletionCtx`, filters visible fields, computes qualified and escaped paths, and delegates tuple/record literal formatting to `render_tuple_lit` or `render_record_lit`. It then builds a completion with symbol kind, lookup text, snippet or plain insert text, docs/deprecation, direct-constructor relevance, type-match relevance, possible ref-match edit, and optional import.

## Dependencies

The file depends on HIR struct/variant metadata, `PathCompletionCtx` and `PathKind`, `SnippetCap`, `Documentation`, `SymbolKind`, shared `RenderContext`, and common relevance helpers.

## Integration Points

`render.rs` delegates enum-variant path completions here before falling back to simple symbol rendering. Struct literal completion producers call `render_struct_literal`. The output integrates with import resolution via `RenderContext.import_to_add`.

## Risks

- Returning `None` when fields are omitted prevents unsafe or incomplete literal suggestions; changing this behavior can expose invalid constructors for private/non-exhaustive fields.
- Qualified labels and lookups intentionally differ to make auto-import suggestions filter well.
- Existing call parentheses and type/use path contexts suppress literal snippets.
- Snippet availability changes labels, lookup strings, and inserted text.

## Test/Build Signals

Coverage is distributed through render and record/type-position tests. Expected outputs exercise tuple/record/unit variant labels, struct literal edits, auto-imported variants, raw identifiers, and non-exhaustive/private-field behavior.
