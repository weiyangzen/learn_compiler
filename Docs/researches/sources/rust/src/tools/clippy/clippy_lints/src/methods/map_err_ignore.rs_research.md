# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/map_err_ignore.rs

## Purpose
Warns when `Result::map_err` uses a wildcard closure parameter and therefore discards the original error.

## Important APIs/Data Structures
The entry point is `check(cx, e, arg)`. It matches closures with `CaptureBy::Ref`, a single parameter, and `PatKind::Wild`.

## Control Flow
The function verifies the method implementation belongs to `Result`. It then matches a non-move closure argument whose only parameter is `_`. On success it emits `MAP_ERR_IGNORE` at the closure declaration span and adds help recommending preserving the original error or using an ignored identifier like `_foo` to silence the lint.

## Dependencies
Uses Clippy diagnostics, method implementation lookup, diagnostic item checks, HIR closure data, capture mode, and pattern nodes.

## Integration Points
Called from the methods lint pass for `map_err` calls. Emits the parent lint.

## Risks
The lint intentionally treats `_foo` differently from `_`: the former documents intentional ignoring. It does not analyze whether the new error stores the source elsewhere.

## Test/Build Signals
Tests should cover `_`, `_err`, named parameters, move closures, non-`Result` methods named `map_err`, and closure span diagnostics.
