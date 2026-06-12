# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/snippet.rs

## Purpose

This file provides prefix snippet completions in expression and item contexts. Built-in snippets include debug-print snippets, `macro_rules!`, test module, and test function templates, and custom configured snippets can add imports and documentation.

## Important APIs/Data Structures

The entry points are `complete_expr_snippet` and `complete_item_snippet`. Private helpers are `snippet`, which creates a snippet completion builder, and `add_custom_completions`, which turns configured `Snippet` values into completion items.

Key context types are `PathCompletionCtx`, `PathExprCtx`, `ItemListKind`, `Qualified`, and `SnippetScope`. `SnippetCap` gates all snippet insertion.

## Control Flow

Both entry points return unless the path is unqualified and no qualifier tokens are already present. They also require `ctx.config.snippet_cap`.

Expression snippets first add custom expression snippets, then when in a block expression add `pd`, `ppd`, and `macro_rules`. Item snippets add custom item snippets, then only in source-file or module item lists add `tmod`, `tfn`, and `macro_rules`; test snippets are intentionally not offered inside block item lists.

`add_custom_completions` first verifies an import insertion scope, then filters configured prefix snippets by scope, computes imports and body, attaches Rust documentation, import edits, detail text, and adds the item.

## Dependencies

The file depends on `ide_db::SnippetCap`, documentation and import insertion APIs, configured `Snippet` data, and local completion builder APIs.

## Integration Points

Snippet completion plugs into path completion for unqualified expression and item positions. It respects user-provided snippets from `CompletionConfig::snippets` and the snippet capability token from `CompletionConfig::snippet_cap`.

## Risks

Custom snippets can require imports, so invalid import scopes must suppress them to avoid broken edits. Offering snippets in qualified paths or after modifiers would produce invalid syntax, hence the early qualifier checks. Test snippets are deliberately limited to module/source-file positions.

## Test/Build Signals

The local test verifies a custom expression snippet that imports `core::ops::ControlFlow`. Built-in snippets are also covered indirectly by many completion expectation tests that include `pd`, `ppd`, `macro_rules`, and item snippets.
