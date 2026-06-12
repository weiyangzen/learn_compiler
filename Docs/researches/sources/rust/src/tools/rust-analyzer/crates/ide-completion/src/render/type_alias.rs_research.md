# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/render/type_alias.rs

## Purpose

`render/type_alias.rs` renders type alias completions, including a variant that inserts `" = "` for associated type implementations or similar contexts.

## Important APIs/Data Structures

- `render_type_alias(ctx, type_alias)` renders a normal alias.
- `render_type_alias_with_eq(ctx, type_alias)` renders an alias label and insertion ending in ` = `.
- The shared private `render` handles documentation, deprecation, details, trait name metadata, and escaped insertion text.

## Control Flow

The renderer obtains the alias name, optionally appends ` = ` to the label and insert text, formats the full alias detail through HIR display, builds a `SymbolKind::TypeAlias` completion, attaches docs/deprecation/relevance, records associated trait names when applicable, and inserts escaped text.

## Dependencies

The file depends on HIR alias metadata and associated-item inspection (`AsAssocItem`, `HirDisplay`), `SymbolKind`, `SmolStr`, and local `CompletionItem`/`RenderContext`.

## Integration Points

Type alias completions are used by path/type-position completion producers and associated-item completion flows. The `with_eq` variant integrates with contexts that complete associated type definitions inside impls.

## Risks

- Adding ` = ` changes both display label and inserted text, so callers must choose the correct entry point.
- Associated trait metadata affects display disambiguation.
- Raw identifiers rely on edition-aware display for insertion.

## Test/Build Signals

Coverage is indirect through type-position, associated-item, and raw identifier completion tests. Build failures would usually show as changed expected completion labels or edit output.
