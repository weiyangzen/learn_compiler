# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/grammar.rs

## Purpose
This file is the root of rust-analyzer's Rust grammar implementation. It declares grammar submodules, top and prefix entry points, incremental reparser selection, and shared helper productions for visibility, ABI, names, return types, errors, and delimited lists.

## Important APIs and data structures
- `entry::prefix` exposes fragment parsers used by macro expansion: visibility, block, stmt, pattern, type, expression, path, item, and meta item.
- `entry::top` exposes source-file, macro statement/item, pattern, type, expression, and meta-item top-level parsers.
- `reparser` maps syntax node kinds to focused reparsing functions.
- `BlockLike` distinguishes block expressions from ordinary expressions for semicolon and macro-call handling.
- Helpers include `opt_visibility`, `abi`, `opt_ret_type`, name/name-ref helpers, `error_block`, `error_let_stmt`, and `delimited`.

## Control flow
Top-level source parsing consumes optional `SHEBANG` and `FRONTMATTER`, then delegates to `items::mod_contents`. Prefix entry points delegate to the corresponding grammar modules for macro fragment parsing. Shared helpers generally start markers, consume expected tokens, call specialized grammar functions, and complete syntax nodes. `delimited` handles comma-separated lists with recovery for missing elements.

## Dependencies
The file depends on parser core types (`Parser`, `Marker`, `CompletedMarker`), generated `SyntaxKind`/`T!` tokens, `TokenSet`, and child grammar modules for attributes, expressions, generics, items, params, paths, patterns, and types.

## Integration points
This is the hub used by parser entry-point enums and by `mbe::expect_fragment`. Child modules use its helper functions via `use super::*`. Incremental parsing calls `reparser` to update subtrees without reparsing entire files.

## Risks
Shared helpers have broad blast radius. Visibility parsing has tuple-field ambiguity; return-type recovery can affect function parsing; `delimited` is used in many list grammars and must consume tokens carefully to avoid infinite loops. Reparser mappings must match node kinds and parent constraints.

## Test/build signals
Inline grammar comments drive parser fixture generation through `xtask`. Source-file tests, macro fragment parsing, and incremental reparse tests are the strongest signals for this file.
