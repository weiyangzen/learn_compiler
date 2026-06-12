# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/item.rs

## Purpose

This file defines the completion item data model, relevance scoring, item kind tagging, reference-match alternatives, import metadata, and the builder used by completion renderers. It is the bridge between semantic completion candidates and the editor-facing completion payload later converted by higher layers.

## Important APIs and Data Structures

- `CompletionItem` is the main completion payload. It includes label data, source replacement range, text edit, snippet flag, kind, lookup/filter text, detail, documentation, deprecation flag, call-info trigger, relevance, optional reference/dereference match, and imports to add.
- `CompletionItemLabel` splits label rendering into primary, left detail, and right detail.
- `CompletionItemImport` stores an import path plus whether the import should be `as _`.
- `CompletionRelevance` records ranking facts such as exact name match, type match, local binding, trait origin, import requirement, private editable status, postfix match, function return classification, skipping completions, local inherent impl presence, and deprecation.
- `CompletionRelevanceTypeMatch`, `CompletionRelevancePostfixMatch`, `CompletionRelevanceFn`, and `CompletionRelevanceReturnType` refine relevance semantics.
- `CompletionItemKind` classifies editor item categories and maps symbol kinds to compact tags.
- `CompletionItemRefMode` represents inserted `&`, `&mut`, or `*` alternatives for candidates that match by reference or dereference.
- `Builder` is the internal construction API used by renderers. It collects mutable item attributes and builds the final immutable `CompletionItem`.

## Control Flow

Completion renderers call `CompletionItem::new` to create a `Builder` with source range, label, kind, and edition. Renderers then set optional fields through builder methods: lookup text, label override, trait name, doc aliases, added text, insert text/snippet, explicit text edit, detail, documentation, deprecation, relevance, call-info trigger, import edits, and reference-match metadata.

`Builder::from_resolution` delegates to `render_path_resolution` with a `RenderContext` seeded from `CompletionContext` and doc aliases. This keeps path resolution rendering centralized while preserving the builder interface.

`Builder::build` finalizes the item. It derives lookup text and insert text defaults from the label, appends doc aliases to left label detail and valid identifier aliases to lookup, adds left-detail annotations for snippets/imports/trait rendering, creates a replacement edit when no explicit edit was supplied, mirrors `deprecated` into `relevance.is_deprecated`, converts `LocatedImport` values into serializable `CompletionItemImport` values, and returns `CompletionItem`.

`CompletionRelevance::score` computes a relative score around `BASE_SCORE`. It penalizes conflicts, non-notable trait methods, operator trait methods, skipping completions, imports, local inherent impls, and deprecated items. It rewards locals, private-editable workspace items, exact expected-name matches, exact or unifying type matches, exact postfix matches, and constructor/builder-like functions with argument-sensitive adjustments. `is_relevant` checks whether the score is above the base threshold.

`CompletionItem::ref_match` creates an alternate label and insertion edit for reference/dereference completions, forcing the alternate relevance to an exact type match.

## Dependencies

The file depends on HIR mutability and import metadata, `ide_db` text edits, snippet capabilities, symbol kinds, documentation, and located imports. It uses `syntax` for `Edition`, `SmolStr`, `TextRange`, `TextSize`, and formatting helpers. `itertools` is used for joining aliases and test sorting; `smallvec` stores the common one-import case efficiently. Internal dependencies include `CompletionContext`, `PathCompletionCtx`, `RenderContext`, and `render_path_resolution`.

## Integration Points

Every completion routine eventually emits `CompletionItem` values through `Completions`. `lib.rs` returns these from `completions`, while `resolve_completion_edits` consumes `CompletionItemImport` values to insert imports later. Render modules use `Builder` for item construction, and clients or conversion layers rely on fields such as `source_range`, `text_edit`, label details, `is_snippet`, deprecation, relevance, call-info triggers, and import metadata. The relevance fields integrate with expected type/name analysis from `context/analysis.rs`.

## Risks

`CompletionItem::source_range` and `text_edit` must remain compatible with client filtering expectations; the comment notes that VS Code silently filters out completions if the edit does not start with the source range text. Relevance scores are relative and hand-tuned, so small changes can reorder unrelated completion categories. `CompletionRelevance::score` rewards `!is_private_editable`, which is counterintuitive from the field comment and should be reviewed carefully before changing. Documentation is stored as owned `'static` despite FIXME notes about a database lifetime. Builder detail rejects multiline strings through a `never!` guard and truncates them, so callers should avoid passing rich detail there. Import conversion depends on edition-aware display and trait underscore-import preference.

## Test and Build Signals

Inline tests verify that `set_deprecated(true)` also sets `item.relevance.is_deprecated`, and that selected relevance configurations sort in the intended ascending score order. Build success checks compatibility with renderers, import assets, text edits, syntax editions, and symbol-kind tagging. Broader behavioral signal comes from completion snapshot tests elsewhere that inspect `CompletionItem` debug output, since this file customizes `Debug` for readable snapshots.
