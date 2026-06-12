# Research: sources/rust-clippy/clippy_lints/src/to_string_trait_impl.rs

## Purpose
Implements the `TO_STRING_TRAIT_IMPL` style lint. It warns on direct implementations of `ToString`, recommending `Display` instead because `ToString` is blanket-implemented for `Display`.

## Important APIs/Data Structures
`ToStringTraitImpl` is a late lint. It inspects `ItemKind::Impl` and the optional trait reference on impl items.

## Control Flow
`check_item` matches impl blocks with `of_trait`. If the trait definition id is the `ToString` diagnostic item, it emits a help diagnostic on the impl span.

## Dependencies
The lint depends on HIR item/impl structures, trait definition lookup, diagnostic item `ToString`, and Clippy diagnostics.

## Integration Points
It plugs into late item checking so resolved trait ids are available and aliases/imports of `ToString` are still detected.

## Risks
The lint does not offer an automatic migration because rewriting `to_string` into `Display::fmt` requires changing the method signature and formatting implementation.

## Test/Build Signals
No inline tests are present. UI tests should cover direct impls through different paths/imports, non-`ToString` impls, and generated-code behavior.
