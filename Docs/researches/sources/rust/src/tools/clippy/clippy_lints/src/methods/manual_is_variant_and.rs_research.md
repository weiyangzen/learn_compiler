# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/manual_is_variant_and.rs

## Purpose
Detects manual implementations of `Option::is_some_and`, `Option::is_none_or`, and `Result::is_ok_and` across several expression shapes.

## Important APIs/Data Structures
`Flavor` distinguishes `Option` and `Result`. `Op` models equality versus inequality. `MapFunc` represents either a closure or function path and can build η-expanded suggestions with optional negation.

## Control Flow
`check_map_unwrap_or_default` rewrites `map(f).unwrap_or_default()` returning bool. `check_map` recognizes comparisons between `map(...)` results and `Some(bool)`/`Ok(bool)`. `check_or` detects `x.is_none() || x.is_some_and(f)` and suggests `is_none_or`. `check_is_some_is_none` detects filter-style manual forms and suggests `as_ref().is_some_and` or `as_ref().is_none_or`.

## Dependencies
Uses Clippy diagnostics, MSRV constants, snippets, spanless expression equality, HIR constructor/path matching, diagnostic type names, and rustc type inspection.

## Integration Points
Called from multiple method and binary-expression recognition sites in the methods lint area. It emits `MANUAL_IS_VARIANT_AND`.

## Risks
Boolean inversion logic is easy to get wrong, especially for `Result` inequality and `is_none_or`. MSRV gates protect newer APIs. Suggestions must preserve closures or expand function paths correctly.

## Test/Build Signals
Tests should cover all entry points, `Option` and `Result`, `==` and `!=`, `Some(true/false)`, `Ok(true/false)`, closures, function paths, inversion, and MSRV boundaries.
