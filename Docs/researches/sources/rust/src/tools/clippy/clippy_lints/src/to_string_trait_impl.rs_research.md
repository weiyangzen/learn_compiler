# Research: sources/rust/src/tools/clippy/clippy_lints/src/to_string_trait_impl.rs

## Purpose
Implements `TO_STRING_TRAIT_IMPL`, which warns on direct implementations of `ToString` and recommends implementing `Display` instead.

## Important APIs/Data Structures
The pass is stateless. It inspects `ItemKind::Impl`, `Impl::of_trait`, and the resolved trait definition id.

## Control Flow
`check_item` matches impl items with a trait, retrieves the trait def id, and lints when rustc marks it as the diagnostic item `ToString`.

## Dependencies
Uses rustc HIR item data, diagnostic item lookup through `sym::ToString`, and Clippy's help diagnostic helper.

## Integration Points
Late item lint. It catches any direct impl path to `ToString` regardless of how the trait is imported.

## Risks
No automated suggestion is provided because translating `to_string` bodies into `fmt` implementations is not mechanical. Rare direct implementations may be intentional but conflict with the standard blanket impl model.

## Test/Build Signals
Tests should cover direct `impl ToString`, imported/qualified trait paths, normal `Display` impls, unrelated traits with similar names, and macro-generated impls if applicable.
