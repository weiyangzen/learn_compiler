# Research: sources/rust/src/tools/clippy/clippy_lints/src/single_char_lifetime_names.rs

## Purpose

Implements the restriction `SINGLE_CHAR_LIFETIME_NAMES` lint, warning on lifetime generic parameters whose names are only one character long.

## Important APIs/Data Structures

The lint is an `EarlyLintPass` over AST `GenericParam` nodes. It checks `GenericParamKind::Lifetime`, skips placeholder lifetimes, and uses `param.ident.as_str().len() <= 2` because lifetime names include the leading apostrophe.

## Control Flow

`check_generic_param` returns for external macro spans, then emits a diagnostic with a help message when a non-placeholder lifetime name is single-character length.

## Dependencies

Depends on rustc AST generic parameter data, `EarlyContext`, source-map macro span checks, and Clippy diagnostic helpers. It does not require type checking or HIR lowering.

## Integration Points

Runs early, so it can catch lifetimes in items before later semantic passes. It is independent of other lifetime-related lints and does not provide a concrete rename suggestion.

## Risks

The lint intentionally conflicts with common Rust convention, so expected use requires local `allow`s. The length check is simple and only validates spelling size, not whether the lifetime is actually unclear.

## Test/Build Signals

UI tests should cover item, impl, trait, and function lifetimes, placeholder lifetimes, macro expansion suppression, and longer names such as `'src`. Build signals are limited to AST generic parameter API changes.
