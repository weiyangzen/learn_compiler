# Research: sources/rust/src/tools/clippy/clippy_lints/src/attrs/deprecated_cfg_attr.rs

## Purpose
This helper detects deprecated `cfg_attr` patterns, especially old rustfmt and `feature = "cargo-clippy"` configurations.

## Important APIs/Data Structures
`check(cx, attr, msrv)` handles `cfg_attr`; `check_clippy(cx, attr)` handles plain `cfg`. Internal helpers recursively inspect meta items and emit `DEPRECATED_CFG_ATTR` or `DEPRECATED_CLIPPY_CFG_ATTR`.

## Control Flow
For `cfg_attr` with exactly two items, the function suggests replacing rustfmt skip cfg-attrs with `#[rustfmt::skip]` when MSRV supports tool attributes and the attribute is outer. Otherwise it recursively searches cfg predicates for deprecated `feature = "cargo-clippy"` and delegates Clippy-specific cfg simplification to `unnecessary_clippy_cfg::check`.

## Dependencies
It depends on parent lint constants and `unnecessary_clippy_cfg`, Clippy diagnostics, MSRV helpers, rustc AST attribute style/meta APIs, and symbols.

## Integration Points
`EarlyAttributes::check_attribute` in `attrs/mod.rs` calls both `check` and `check_clippy`.

## Risks
The rustfmt replacement only handles a narrow two-item `cfg_attr` shape. Recursive cfg scanning must stay aligned with rustc meta item structures. Suggestions are machine-applicable only for recognized simple replacements.

## Test/Build Signals
Tests should cover rustfmt skip forms, nested `any/all/not`, `feature = "cargo-clippy"`, plain `cfg`, `cfg_attr`, inner attributes, and MSRV gating.
