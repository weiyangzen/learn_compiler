# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/explicit_into_iter_loop.rs

## Purpose
This helper implements `EXPLICIT_INTO_ITER_LOOP`, suggesting simpler loop syntax instead of explicit `.into_iter()` calls when looping over containers.

## Important APIs/Data Structures
The helper exposes `check(cx, self_arg, call_expr)`. `AdjustKind` records whether the replacement needs no prefix, borrow, mutable borrow, reborrow, or mutable reborrow. It inspects rustc adjustment lists to preserve semantics.

## Control Flow
The check first verifies that the method call resolves to `IntoIterator::into_iter`. It examines the receiver type and adjustments. Supported adjustment patterns include no adjustment, an auto-borrow, and a deref followed by an auto-borrow where reborrow may be needed. It builds the replacement from the receiver snippet plus the appropriate prefix and emits a machine-applicable suggestion on the call expression.

## Dependencies
Dependencies include type-dependent method resolution, diagnostic item matching for `IntoIterator`, rustc adjustment data, source snippets with context, and Clippy diagnostics.

## Integration Points
The file is a helper for the aggregate `loops` lint pass and emits through `EXPLICIT_INTO_ITER_LOOP`. It is paired with `explicit_iter_loop.rs`, which handles `.iter()` and `.iter_mut()` calls.

## Risks
Unsupported adjustment patterns are skipped to avoid changing move/borrow semantics. Reborrow handling is delicate for references and mutable receivers. Suggestion applicability is machine-applicable only for recognized simple cases.

## Test/Build Signals
Tests should cover owned containers, borrowed containers, mutable borrowed containers, reborrows, explicit `.into_iter()` in for loops, and unsupported adjustments that should not lint. Build signals are correct method-resolution and adjustment APIs.
