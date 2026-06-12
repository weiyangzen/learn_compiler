# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/render/union_literal.rs

## Purpose

`render/union_literal.rs` renders union literal completions. Because union literals initialize exactly one field, it provides snippet choices for visible fields and displays all visible field types in detail text.

## Important APIs/Data Structures

- `render_union_literal(ctx, un, path, local_name) -> Option<CompletionItem>` is the only entry point.
- It uses `visible_fields` to filter inaccessible fields and detect omitted fields.
- It uses `format_literal_label` and `format_literal_lookup` with `StructKind::Record` to align display/filtering with record-style literal syntax.

## Control Flow

The function resolves the local or qualified union name, creates a union completion item, filters visible fields, and returns `None` if none are visible. With snippet support it inserts a choice placeholder for field names and a value placeholder; without snippets it emits each visible field with `: ()`. Detail text shows field types and appends `..` when private or non-exhaustive fields are omitted. Docs, deprecation, relevance, and snippet/plain insertion are attached before building.

## Dependencies

The file depends on HIR union fields and display, `SymbolKind`, `CompletionItemKind`, `itertools`, syntax string helpers, `RenderContext`, and shared variant helpers.

## Integration Points

Union literal completion producers call this renderer when a union type can be constructed. Its output uses the same completion item pipeline as struct and enum literal completions.

## Risks

- Snippet choice syntax must list only visible field names and remain valid for clients.
- Union construction with no visible fields is suppressed; callers must handle `None`.
- Detail text uses the verbatim qualified name while insertion uses escaped edition-aware text.
- Non-exhaustive/private-field indicators affect user trust in generated literal completeness.

## Test/Build Signals

Signals are likely in record/literal and render completion tests that assert union labels, raw identifiers, qualified names, and private/non-exhaustive field behavior. No inline tests are present in this file.
