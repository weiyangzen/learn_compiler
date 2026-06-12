# Research: sources/rust/src/tools/rust-analyzer/crates/parser/src/grammar/items.rs

## Purpose
This file coordinates item parsing for modules, block items, associated items, macro definitions/calls, extern crates, modules, type aliases, functions, token trees, and modifier handling. It re-exports selected child item parsers for reparsing and cross-module use.

## Important APIs and data structures
- `mod_contents` parses repeated module contents with optional right-brace stopping.
- `ITEM_RECOVERY_SET` is the shared recovery token set for item contexts.
- `item_or_macro`, `opt_item`, and `opt_item_without_modifiers` form the item dispatch pipeline.
- `mod_item`, `item_list`, `extern_item_list`, `macro_call_after_excl`, and `token_tree` are reusable public helpers.
- Private parsers handle extern crate, type alias, `macro_rules!`, `macro`, functions, and item macro calls.

## Control flow
`item_or_macro` consumes outer attributes, tries ordinary item parsing, then falls back to path-like macro calls or error recovery. `opt_item` handles visibility, implementation restrictions, modifiers (`const`, `async`, `gen`, `unsafe`, `safe`, `extern`, `auto`, `default`), then dispatches to function, const/static, trait/impl, type alias, or extern block parsing. `opt_item_without_modifiers` handles unmodified forms. Token-tree parsing recursively consumes balanced delimiters.

## Dependencies
The module depends on child item modules (`adt`, `consts`, `traits`, `use_item`) and broader grammar modules for attributes, expressions, generic params, params, paths, and types.

## Integration points
Top-level source parsing, block statement parsing, trait/impl associated item lists, extern blocks, macro expressions, and incremental reparsing all call into this file. `mbe` macro output eventually re-enters these item parsers through parser entry points.

## Risks
Modifier lookahead is complex and context-sensitive, especially distinguishing async/gen blocks from item modifiers and safe only inside extern contexts. Macro call parsing must distinguish item macros from path errors. Recursive `token_tree` recovery must preserve delimiter balance and avoid swallowing following items.

## Test/build signals
Inline tests cover module contents, item recovery, modifiers, extern blocks, macro definitions, functions, token trees, and many error cases. Full parser fixtures for item-heavy Rust files are the key signal.
