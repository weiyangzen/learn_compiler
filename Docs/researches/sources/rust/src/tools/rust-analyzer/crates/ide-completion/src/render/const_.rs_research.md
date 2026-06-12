# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/render/const_.rs

## Purpose

`render/const_.rs` renders `hir::Const` definitions into completion items. It handles plain constants and associated constants, preserving documentation, deprecation state, trait association metadata, display detail, and escaped insertion text.

## Important APIs/Data Structures

- `render_const(ctx, const_) -> Option<CompletionItem>` is the public entry point.
- The private `render` helper extracts the constant name, display detail, docs, deprecation status, and associated-trait information.
- `RenderContext` supplies the database, source range, edition, display target, and baseline relevance.

## Control Flow

Rendering fails early if the constant has no name. Otherwise the function builds a `SymbolKind::Const` item using the unescaped name for the label, attaches docs/deprecation/detail/relevance, records a trait name if the const is an assoc item in a trait or trait impl, sets the escaped insert text, and builds the final item.

## Dependencies

The file depends on `hir::{AsAssocItem, HirDisplay}` for associated-item inspection and signature display, `ide_db::SymbolKind` for item classification, `syntax::ToSmolStr` for compact strings, and local `CompletionItem`/`RenderContext` APIs.

## Integration Points

Const rendering is used by completion paths that surface constants and associated constants. The generated item participates in the shared completion relevance and import/edit pipeline through `RenderContext` and `CompletionItem`.

## Risks

- Anonymous or malformed constants return `None`; callers must tolerate missing completions.
- Associated trait names are metadata only; changing them can affect client display without changing insertion behavior.
- Raw identifier handling relies on `display(... edition)` for insertion, while labels use the unescaped name.

## Test/Build Signals

Coverage is indirect through path and associated-item completion tests in the `ide-completion` suite. Relevant signals include expected labels/details for constants, deprecated assoc items, and raw identifier completions.
