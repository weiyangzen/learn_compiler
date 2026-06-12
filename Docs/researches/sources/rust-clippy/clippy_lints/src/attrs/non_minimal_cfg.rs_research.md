# Research: sources/rust-clippy/clippy_lints/src/attrs/non_minimal_cfg.rs

## Purpose

`non_minimal_cfg.rs` implements `NON_MINIMAL_CFG`, detecting redundant `any(...)` or `all(...)` wrappers inside `#[cfg]` attributes.

## Important APIs/Data Structures

The public module entry is `check(cx, attr)`. The recursive helper `check_nested_cfg` walks `MetaItemInner` lists and examines `MetaItemKind::List` entries named `any` or `all`.

## Control Flow

`check` only proceeds for attributes named `cfg` with a meta-item list. `check_nested_cfg` recursively descends nested cfg predicates, lints `any` or `all` with a single child and suggests replacing the wrapper with the child snippet, and also lints empty `all()` as unnecessary.

## Dependencies

Dependencies are the parent `Attribute` alias and `NON_MINIMAL_CFG`, `clippy_utils::diagnostics::span_lint_and_then`, `SpanRangeExt`, rustc AST meta-item types, `Applicability`, `EarlyContext`, and `sym`.

## Integration Points

The file is called from `EarlyAttributes::check_attribute`, before later HIR passes. It contributes a focused cfg simplification check to the broader attrs module.

## Risks

Risks are mostly syntax and applicability risks. Suggestions depend on source text availability and are marked maybe incorrect. The check only handles `#[cfg]`, not all possible cfg-like macro contexts.

## Test/Build Signals

Build signals are successful integration with `attrs/mod.rs`. UI tests should cover one-child `any` and `all`, nested forms, empty `all()`, non-cfg attributes, and unavailable snippets.
