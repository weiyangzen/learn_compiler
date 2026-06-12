# Research: sources/rust/src/tools/rust-analyzer/crates/ide-completion/src/completions/item_list.rs

## Purpose
This module completes item-list keywords and module/macro paths in source files, modules, impls, traits, extern blocks, and expression block item positions.

## Important APIs/data structures
- `complete_item_list_in_expr` handles item keywords inside expression block contexts.
- `complete_item_list` handles item-list path completion by `ItemListKind`.
- `add_keywords` centralizes context-sensitive keyword and snippet insertion.
- It exposes submodule `trait_impl` for trait-impl item completions.

## Control flow
Expression-block completion requires a block-expression context and trivial path, then adds block item keywords. General item-list completion adds keywords for trivial non-trait-impl paths, then handles qualified module paths, absolute crate roots, and unqualified module/macro names from scope. `add_keywords` branches on item-list kind and qualifier tokens: it treats unsafe/safe extern blocks specially, handles existing `unsafe`/`async` qualifiers early, adds visibility snippets where legal, emits item keywords for source/module lists, and adjusts extern block, trait, impl, and block-specific snippets.

## Dependencies
It depends on completion context qualifier classification, `ItemListKind`, path context qualification, HIR module scopes, and shared completion keyword/module/macro add methods.

## Integration points
`completions.rs` calls this for `PathKind::Item` and from expression path completion when inside block expressions. Trait impl member completion is delegated to `item_list::trait_impl` elsewhere.

## Risks
Rust item grammar has many qualifier combinations; the early-return branches for unsafe/async/safe/external contexts must remain aligned with parser behavior. Keyword snippets include braces/semicolons and can become invalid if context flags are wrong. Trait impl completions are intentionally excluded from generic keyword handling.

## Test/build signals
No inline tests are present in this file, but item-list completion fixtures should cover source files, modules, impls, traits, extern blocks, unsafe extern blocks, visibility qualifiers, async/unsafe qualifiers, expression blocks, and module/macro path completions.
