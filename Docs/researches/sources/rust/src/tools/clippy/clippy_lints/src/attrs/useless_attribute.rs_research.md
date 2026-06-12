# Research: sources/rust/src/tools/clippy/clippy_lints/src/attrs/useless_attribute.rs

## Purpose
This helper implements `USELESS_ATTRIBUTE`, detecting lint-level attributes on `use` and `extern crate` items where crate-level attributes were likely intended or where the lint cannot apply.

## Important APIs/Data Structures
`check(cx, item, attrs)` iterates item attributes and lint lists. It uses utility functions `is_lint_level`, `is_word`, and `namespace_and_lint`.

## Control Flow
The function skips macro-generated attributes. For `use` items, it permits known rustc and Clippy lints that can reasonably apply to imports; for `extern crate`, it permits `unused_imports` with `macro_use` and `unused_extern_crates`. Otherwise it spans the first line of the attribute and suggests replacing `#[` with `#![` if source text contains an attribute opener.

## Dependencies
It depends on parent constants, `attrs::utils`, Clippy diagnostics, source helpers, rustc AST item/attribute types, early lint context, symbols, and applicability.

## Integration Points
`PostExpansionEarlyAttributes::check_item` calls this only for `ExternCrate` and `Use` AST items.

## Risks
The allowlist must track lint behavior over time. The suggestion assumes the user intended a crate-level attribute, which may not always be true.

## Test/Build Signals
Tests should cover allowed import lints, useless import lints, extern crate exceptions, `macro_use`, macro-generated attributes, and the inner-attribute suggestion.
