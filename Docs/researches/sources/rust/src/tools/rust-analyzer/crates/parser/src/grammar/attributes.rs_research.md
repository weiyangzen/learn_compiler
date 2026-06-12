# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/grammar/attributes.rs

## Purpose
This file parses Rust attributes and meta items, including inner/outer attributes, `cfg`, `cfg_attr`, unsafe meta wrappers, path meta, key-value meta, and token-tree meta.

## Important APIs and data structures
- `ATTRIBUTE_FIRST` identifies `#` as the attribute starter.
- `inner_attrs` and `outer_attrs` consume repeated attribute sequences.
- `attr` builds `ATTR` nodes around `#[...]` or `#![...]`.
- `meta` is the public meta-item parser.
- `cfg_predicate`, `cfg_meta`, and `cfg_attr_meta` parse structured cfg-specific forms.

## Control flow
Attribute parsing consumes `#`, optional `!`, a bracketed meta item, then completes an `ATTR`. `meta` first handles `unsafe(...)`, then special-cases `cfg` and `cfg_attr` when followed by parentheses, otherwise parses an attribute path and chooses key-value, token-tree, or path meta based on the next token. `cfg_predicate` recursively parses atoms, key-value predicates, and composite predicate lists.

## Dependencies
The module depends on shared grammar helpers from `grammar.rs`, `paths::attr_path`, `expressions::expr`, `items::token_tree`, and `delimited`.

## Integration points
Attributes are consumed by item, statement, parameter, generic parameter, field, variant, and match-arm grammar modules. `entry::prefix::meta_item` uses `meta` for macro fragment parsing.

## Risks
`cfg`/`cfg_attr` parsing is context-sensitive and uses contextual keywords; misclassification can affect completion and diagnostics. Key-value meta delegates to expression parsing, so recovery must avoid swallowing following attributes or items. Unsafe meta wrapping recurses into `meta`, making delimiter recovery important.

## Test/build signals
Inline tests cover cfg predicates, cfg_attr, simple/unsafe metas, and recovery. Parser fixture tests for attributes on items, expressions, generic params, and fields provide integration coverage.
