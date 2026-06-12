# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/tests/item.rs

## Purpose
This file tests completion in item-level syntax that is not simply an item-list cursor. It covers impl/trait headers, `where` keyword insertion, visibility and unsafe keyword spacing, macro-generated item contexts, and enum variant completion through aliases.

## Important APIs/data structures
The tests use `expect_test::{Expect, expect}` and harness functions `check`, `check_edit`, and `check_with_base_items`. The fixtures exercise Rust item syntax such as `impl Trait for Type`, trait definitions, function item `where` clauses, record fields, visibility modifiers, `unsafe`, `for`, macros, and hidden enum aliases.

## Control flow
Tests place `$0` around partially written item headers and compare either full completion lists or exact edit results. Edit tests select a candidate such as `where`, `pub`, `unsafe`, or `for` and assert the modified source, including whitespace. Snapshot tests assert the set of valid item/type/trait completions for the syntactic position.

## Dependencies
The file relies on parser recovery for incomplete item headers, context analysis distinguishing item positions from expression or type positions, snippet/edit insertion, macro expansion for item macros, and name resolution for target traits/types and enum variants.

## Integration points
These tests guard the completion paths used while declaring impl blocks, trait definitions, item-level clauses, and macro-expanded items. They integrate with keyword completion, path/type completion, item macro handling, and visibility/unsafe modifier insertion.

## Risks
Small whitespace changes in keyword edit handlers can break expected edits. Parser changes can move a cursor from item context to statement or expression context, causing unrelated completion sets. Macro tests are sensitive to how macro-generated syntax is mapped back to source, and hidden alias completion depends on semantic resolution through private or re-exported paths.

## Test/build signals
Focused signals include `target_type_or_trait_in_impl_block`, `completes_where`, `completes_where_in_stmt_list`, `add_space_after_vis_kw`, `add_space_after_unsafe_kw`, `add_space_after_for_where_kw`, `test_is_not_considered_macro`, `expression_in_item_macro`, and `completes_variant_through_hidden_enum_alias`.
