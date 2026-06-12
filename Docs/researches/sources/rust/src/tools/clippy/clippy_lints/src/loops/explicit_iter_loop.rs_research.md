# Research: sources/rust/src/tools/clippy/clippy_lints/src/loops/explicit_iter_loop.rs

## Purpose
This helper implements `EXPLICIT_ITER_LOOP`, suggesting looping over references to containers instead of explicit `.iter()` or `.iter_mut()` calls when the simpler form has equivalent iterator behavior.

## Important APIs/Data Structures
The helper exposes `check(cx, self_arg, call_expr, msrv, enforce_iter_loop_reborrow)`. `AdjustKind` records required replacement prefixes such as `&`, `&mut`, `*`, `&*`, or `&mut *`. The core `is_ref_iterable` helper verifies that the method return type equals `<receiver as IntoIterator>::IntoIter` under normalization.

## Control Flow
`check` calls `is_ref_iterable`, applies MSRV gates for array `IntoIterator` behavior and boxed values, then emits a suggestion using the computed adjustment prefix. `is_ref_iterable` resolves the method signature, confirms the requested self type implements `IntoIterator`, compares normalized `IntoIter` projection to the method return type, and then tests possible receiver rewrites: by-value for `Copy` receivers, borrow, mutable reborrow, autoderef/autoborrow, and deref for copy targets.

## Dependencies
Dependencies include rustc type adjustments, trait implementation and normalized projection helpers, MSRV constants for arrays and boxes, `is_copy`, source snippets, and parent loop lint constants.

## Integration Points
The file is called by the aggregate `loops` pass and emits through `EXPLICIT_ITER_LOOP`. Its MSRV and reborrow policy are supplied by the parent `Loops` configuration.

## Risks
The lint must prove iterator equivalence to avoid changing iteration item types or ownership. Array and box behavior changed across Rust versions, so MSRV gates are critical. Mutable reborrow behavior is configurable because it can be less obvious to readers.

## Test/Build Signals
Tests should cover `.iter()`, `.iter_mut()`, arrays under different MSRVs, boxes under MSRV gates, copy receivers, mutable references, autoderef/autoborrow patterns, and cases where return type differs from `IntoIterator::IntoIter`. Build signals include successful normalized projection comparison.
