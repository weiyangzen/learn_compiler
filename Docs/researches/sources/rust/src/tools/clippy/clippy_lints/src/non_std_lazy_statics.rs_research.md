# Research: sources/rust/src/tools/clippy/clippy_lints/src/non_std_lazy_statics.rs

## Purpose
Suggests replacing `lazy_static!` or `once_cell::sync::Lazy` statics with `std::sync::LazyLock` when MSRV and crate context allow it.

## Important APIs/data structures
`NonStdLazyStatic` stores MSRV, discovered `once_cell` crates, replacement function `DefId`s, candidate `LazyInfo` records, and whether other once_cell types are used. `LazyInfo` records the type span without generic args and constructor/helper call spans.

## Control flow
`check_crate` discovers once_cell crates and maps known function replacements. `check_item` emits for `lazy_static!` macro statics or records `once_cell::sync::Lazy` statics. `check_expr` attaches replaceable calls like `Lazy::force` or `Lazy::new` to recorded statics. `check_ty` suppresses the whole once_cell-type replacement if other once_cell types are used. `check_crate_post` emits accumulated suggestions.

## Dependencies
Uses Clippy MSRV, no-std detection, path lookup/matching, root macro calls, expression visitors, body typeck, and diagnostic multipart suggestions.

## Integration points
The lint is crate-stateful because it must know dependency usage and collect call replacements before deciding applicability.

## Risks
It avoids suggestions when MSRV is below LazyLock, in no-std crates, or when once_cell remains needed for other types. Some once_cell functions have no stable LazyLock replacement, downgrading applicability.

## Test/build signals
Tests should cover MSRV gates, no-std crates, lazy_static macros, direct Lazy statics, function replacements, unsupported functions, other once_cell types, imports/qualified paths, and multipart rustfix.
