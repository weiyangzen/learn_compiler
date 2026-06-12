# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/map_unwrap_or.rs

## Purpose
Detects `map(f).unwrap_or(a)` on `Option` and, when MSRV permits, `Result`, and suggests `map_or`, `and_then`, `is_some_and`, or `is_ok_and` as appropriate.

## Important APIs/Data Structures
The entry point is `check(cx, expr, recv, map_arg, unwrap_recv, unwrap_arg, map_span, msrv)`. `SuggestedKind` classifies the replacement. `UnwrapVisitor` collects locals moved by the fallback expression, and `ReferenceVisitor` finds earlier references that would make eager `map_or` invalid.

## Control Flow
The lint classifies the receiver as `Option` or MSRV-supported `Result`. For non-`Copy` fallback arguments, it scans the enclosing body to avoid borrow-checking regressions where `map_or` would move before a borrow used by the closure. It requires matching syntax context, then chooses `and_then` for `unwrap_or(None)`, variant-and methods for false boolean fallbacks, otherwise `map_or`. It emits multipart edits replacing the map method, removing `unwrap_or`, and inserting fallback argument order when needed.

## Dependencies
Uses Clippy diagnostics, MSRV gates, snippets, copy detection, rustc HIR visitors, lang items, type inspection, and nested HIR traversal.

## Integration Points
Called from method-chain analysis for `unwrap_or` after `map`. Emits `MAP_UNWRAP_OR`.

## Risks
Evaluation order and moves are the main risk. The visitors are specifically designed to avoid suggestions that would introduce borrow-check errors.

## Test/Build Signals
Tests should include `Option`, `Result`, `None`, `false`, non-copy fallback moves, borrowed variables before fallback, arrays/slices, syntax-context mismatches, and MSRV boundaries.
