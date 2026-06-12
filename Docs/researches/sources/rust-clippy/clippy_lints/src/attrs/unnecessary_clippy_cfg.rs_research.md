# Research: sources/rust-clippy/clippy_lints/src/attrs/unnecessary_clippy_cfg.rs

## Purpose

`unnecessary_clippy_cfg.rs` implements `UNNECESSARY_CLIPPY_CFG`, finding `cfg_attr(clippy, allow/warn/deny/forbid(clippy::...))` forms that do not need a `clippy` cfg guard.

## Important APIs/Data Structures

The entry point is `check(cx, cfg_attr, behind_cfg_attr, attr)`. It uses lint-level parsing through `Level::from_symbol`, collects spans of `clippy::lint` entries, and preserves inner versus outer attribute style.

## Control Flow

The function verifies the outer cfg predicate is `clippy`, the guarded attribute is a lint-level attribute, and its list contains Clippy lints. If every listed lint is a Clippy lint, it suggests replacing the whole `cfg_attr` with the guarded lint attribute. If only some entries are Clippy lints, it emits a note showing the separated Clippy lint attribute.

## Dependencies

Dependencies are the parent `Attribute` and lint constant, Clippy diagnostics and source-text helpers, `itertools::Itertools`, rustc AST `AttrStyle`, lint `Level`, `EarlyContext`, and `sym`.

## Integration Points

This module is used by the attrs cfg-attribute handling path. It complements `DEPRECATED_CLIPPY_CFG_ATTR` by addressing unnecessary Clippy-only lint guards rather than deprecated `cargo-clippy` feature cfgs.

## Risks

Risks include mixed lint lists, source text loss, and preserving `#![...]` versus `#[...]` style. Partial-list diagnostics are notes rather than direct machine edits to avoid unsafe rewriting.

## Test/Build Signals

Build signals are integration with the early attrs pass. UI tests should cover inner and outer attributes, all-Clippy lists, mixed lists, non-lint attributes, and cfg predicates other than `clippy`.
