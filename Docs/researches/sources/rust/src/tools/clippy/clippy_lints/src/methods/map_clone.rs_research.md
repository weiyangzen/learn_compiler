# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/map_clone.rs

## Purpose
Detects explicit cloning or copying inside `.map(...)` and suggests dedicated `.cloned()` or `.copied()` methods, or removing needless clone maps.

## Important APIs/Data Structures
The entry point is `check(cx, e, recv, arg, msrv)`. Helpers include `should_run_lint`, `handle_path`, `ident_eq`, `lint_needless_cloning`, `lint_path`, and `lint_explicit_closure`.

## Control Flow
The lint first determines whether the map belongs to `Iterator`, `Option`, or `Result`, avoiding overlap with `useless_asref` for `as_ref().map(...)`. It then recognizes closures like `|x| x.clone()`, `|&x| x`, `|x| *x`, and paths such as `Clone::clone`. It checks clone trait resolution, avoids overloaded autoderef, determines whether the underlying type is `Copy`, and emits the appropriate suggestion.

## Dependencies
Uses Clippy diagnostics, MSRV for `Iterator::copied`, block peeling, snippet extraction, copy detection, clone-call policy, rustc HIR patterns, type adjustments, lang items, and mutability metadata.

## Integration Points
Called from method lint dispatch for `map`. Emits `MAP_CLONE`.

## Risks
Autoderef and `Clone::clone` as a function can alter semantics. The implementation rejects overloaded derefs and types where clone should be called as a function.

## Test/Build Signals
Tests should include iterator, option, result, `as_ref` overlap, closure forms, `Clone::clone`, `Copy` and non-`Copy` types, overloaded deref, and MSRV below `copied`.
