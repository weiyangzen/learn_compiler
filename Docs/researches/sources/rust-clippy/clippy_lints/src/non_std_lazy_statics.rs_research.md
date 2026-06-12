# Research: sources/rust-clippy/clippy_lints/src/non_std_lazy_statics.rs

## Purpose
Suggests replacing `lazy_static!` or static `once_cell::sync::Lazy` values with `std::sync::LazyLock` when the MSRV and crate context allow it.

## Important APIs/Data Structures
`NonStdLazyStatic` tracks MSRV, `once_cell` crate numbers, function replacement `DefId`s, candidate statics as `LazyInfo`, and whether other `once_cell` types are used. `FUNCTION_REPLACEMENTS` maps supported `Lazy` functions to `LazyLock` equivalents.

## Control Flow
`check_crate` populates crate and function maps. `check_item` lints `lazy_static!` macro statics directly and records `once_cell::sync::Lazy` statics. Static bodies are scanned for `Lazy::new`. `check_expr` records later calls such as `Lazy::force`. `check_ty` suppresses final linting if other `once_cell` types are present. `check_crate_post` emits multipart suggestions.

## Dependencies
Uses Clippy config/MSRV, no-std detection, path lookup, macro root calls, HIR static bodies, type paths, and function `DefId` resolution.

## Integration Points
The lint is crate-wide because replacement safety depends on all `once_cell` type usage.

## Risks
Suggestions become unspecified when a used API has no stable `LazyLock` replacement. MSRV and no-std gates are essential.

## Test/Build Signals
Tests should cover MSRV boundaries, no-std crates, `lazy_static!`, `Lazy::new`, force/get calls, other once_cell types, imported paths, and multipart suggestions.
