# Research: sources/rust/src/tools/clippy/clippy_lints/src/methods/manual_option_zip.rs

## Purpose
Detects `a.and_then(|a| b.map(|b| (a, b)))` style manual implementations of `Option::zip`.

## Important APIs/Data Structures
The entry point is `check(cx, expr, recv, arg, msrv)`. Helper `zip_operands` maps tuple element order to the correct `.zip()` receiver and argument.

## Control Flow
The lint matches an outer `and_then` closure binding, verifies the receiver is `Option`, then matches an inner `map` call on another `Option`. It ensures the inner receiver does not use the outer parameter. It then requires an inner closure producing a two-element tuple containing the outer and inner params in either order. If the MSRV supports `Option::zip`, it suggests `recv.zip(map_recv)` or the reversed equivalent.

## Dependencies
Uses Clippy diagnostics, MSRV, block peeling, usage analysis, source snippets, HIR closure/pattern matching, and diagnostic item symbols.

## Integration Points
Called from the methods lint pass when analyzing `and_then` chains. Emits `MANUAL_OPTION_ZIP`.

## Risks
The receiver-use guard is important because `b` depending on `a` cannot be rewritten to independent `zip`. Tuple order must be preserved.

## Test/Build Signals
Tests should cover normal and reversed tuple order, `b` depending on `a`, non-`Option` receivers, block bodies, and MSRV below `Option::zip`.
