# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/tests/item_list.rs

## Purpose
This file validates completion when the cursor is inside item lists: source files, modules, impl blocks, trait blocks, trait impls, extern blocks, and macro-generated item lists. It ensures only syntactically valid item keywords and snippets are offered for each enclosing list.

## Important APIs/data structures
The file imports `expect_test::expect` and uses `check`, `check_edit`, and `check_with_base_items`. Fixtures exercise `ast` item-list contexts indirectly through Rust snippets containing attributes, inner attributes, visibility, `unsafe`, `async`, ABI strings, `extern`, trait/impl associated items, unstable items, unit structs, impl trait declarations, and tokens from macros.

## Control flow
Each test calls the harness with a fixture containing `$0` at an item-list position. Snapshot tests compare allowed item completions and keywords; edit tests assert how selected snippets are inserted. The suite moves through increasingly specialized contexts: generic module/source item lists, modifier-prefixed lists, impl/trait associated item lists, extern blocks, and macro token recovery.

## Dependencies
These tests depend on syntax context classification, keyword/snippet completion, parser recovery after modifiers or missing bodies, stability filtering, macro expansion, and base fixture items. They also depend on snapshot rendering for item kinds and snippets.

## Integration points
Item-list completion is the editor surface used when adding declarations. This file integrates completion context analysis with Rust grammar rules for item placement, trait/impl associated item restrictions, and extern block declarations. It also protects special handling for attributes and macro-originated tokens.

## Risks
Item-list context can be misclassified after incomplete syntax such as `unsafe`, `extern`, missing trait bodies, or half-written ABI strings. That can lead to invalid keywords or missing associated item snippets. Stability filtering in trait impls and macro token mapping can regress independently from ordinary item-list logic.

## Test/build signals
The key signal is the `item_list` test module. Important cases include `in_mod_item_list`, `in_source_file_item_list`, `in_item_list_after_attr`, `after_unsafe_token`, `after_async_token`, `after_visibility`, `after_abi`, `in_impl_assoc_item_list`, `in_trait_assoc_item_list`, unstable item tests, `inside_extern_blocks`, and `tokens_from_macro`.
