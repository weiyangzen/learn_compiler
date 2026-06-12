# Research: sources/rust/src/tools/rust-analyzer/editors/code/ra_syntax_tree.tmGrammar.json

## Purpose
This TextMate grammar provides syntax highlighting for rust-analyzer syntax-tree dump files with the `.rast` extension and `source.ra_syntax_tree` scope.

## Important APIs/Data Structures
- `$schema` points at the TextMate language grammar schema.
- `scopeName` is `source.ra_syntax_tree`, matching the VS Code grammar contribution in `package.json`.
- Top-level `patterns` include three repository rules: `node_type`, `node_range_index`, and `token_text`.
- `node_type` matches uppercase syntax-node names before `@` and scopes them as `entity.name.class`.
- `node_range_index` highlights digit runs as `constant.numeric`.
- `token_text` highlights quoted token text as `string`.
- `fileTypes` registers `rast`.

## Control Flow
VS Code loads this grammar through the `package.json` grammar contribution for language `ra_syntax_tree`. TextMate scans each syntax-tree dump line, first matching node names, then numeric ranges/indices, then quoted token text. Highlighting is purely declarative and has no runtime code path.

## Dependencies
The grammar depends on VS Code/TextMate grammar support and on the `package.json` language/grammar declarations that associate `.rast` files with `ra_syntax_tree`. It assumes rust-analyzer syntax-tree output uses uppercase node names followed by `@`, numeric ranges, and quoted token text.

## Integration Points
The syntax-tree explorer and any exported `.rast` syntax-tree dumps can use this grammar for readable highlighting. It integrates with the extension manifest's language declaration and the syntax-tree-related commands/views.

## Risks
- The token-text pattern is greedy within a line and does not model escaped quotes precisely.
- Every digit run receives numeric scope, including digits inside ranges and possibly inside quoted text if TextMate precedence changes.
- If syntax-tree dump formatting changes away from uppercase names before `@`, node highlighting will stop matching.

## Test/Build Signals
Signals are VS Code grammar loading without schema errors and visual inspection of `.rast` files. The extension build should include this file, and package validation should confirm the manifest path resolves.
