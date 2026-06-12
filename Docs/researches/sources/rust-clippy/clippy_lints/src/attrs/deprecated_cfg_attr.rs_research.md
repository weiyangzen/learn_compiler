# Research: sources/rust-clippy/clippy_lints/src/attrs/deprecated_cfg_attr.rs

## Purpose
This file checks deprecated cfg-attribute forms: rustfmt `cfg_attr` usage and `feature = "cargo-clippy"` cfg predicates.

## Important APIs/data structures
Public checks are `check(cx, attr, msrv)` and `check_clippy(cx, attr)`. Helpers `check_deprecated_cfg_recursively` and `check_cargo_clippy_attr` recurse through cfg meta items. It uses parent lints `DEPRECATED_CFG_ATTR` and `DEPRECATED_CLIPPY_CFG_ATTR`.

## Control flow
`check` matches two-item `cfg_attr` attributes. If the feature side is `rustfmt`, MSRV supports tool attributes, and the payload is rustfmt skip, it suggests `#[rustfmt::skip]`; otherwise it recursively checks the cfg condition and delegates unnecessary Clippy cfg checks. `check_clippy` scans `cfg(...)` lists for deprecated cargo-clippy feature predicates.

## Dependencies
It depends on rustc AST attributes/meta items, `MsrvStack`, `msrvs::TOOL_ATTRIBUTES`, and sibling `unnecessary_clippy_cfg`.

## Integration points
Called from the attrs lint module during early attribute analysis.

## Risks
The rustfmt replacement only handles outer attributes because custom inner tool attributes are unstable. Recursive cfg parsing must preserve logical wrappers like `any`, `all`, and `not`.

## Test/build signals
UI tests should cover rustfmt cfg_attr replacement, MSRV gating, nested cfg predicates, and cargo-clippy-to-clippy suggestions.
