# Research: sources/rust-clippy/clippy_lints/src/loops/explicit_into_iter_loop.rs

## Purpose
This file implements `EXPLICIT_INTO_ITER_LOOP`, suggesting direct iteration over a container instead of writing `.into_iter()` in a for-loop argument when the direct form is equivalent and clearer.

## Important APIs/data structures
The main entry point is `check(cx, self_arg, call_expr)`. `AdjustKind` encodes the receiver adjustment needed in the suggestion: no adjustment, borrow, mutable borrow, reborrow, or mutable reborrow. Its `display` method returns the textual prefix.

## Control flow
The checker verifies that the method call belongs to the `IntoIterator` diagnostic item. It then inspects typeck adjustments on the receiver. Supported adjustment patterns include no adjustment, autoref, and deref followed by autoref. Unsupported adjustment chains return early. It builds a context-aware snippet for the receiver and emits a replacement containing the needed adjustment prefix.

## Dependencies
It depends on type-based resolution helpers (`MaybeDef`, `MaybeTypeckRes`), rustc type adjustments (`Adjust`, `Adjustment`, `AutoBorrow`), and Clippy source snippet helpers.

## Integration points
`loops/mod.rs` invokes this from `check_for_loop_arg` when a for-loop argument is a zero-argument method named `into_iter`. It is separate from `explicit_iter_loop`, which handles `.iter()` and `.iter_mut()`.

## Risks
The check is deliberately limited to known adjustment forms. Complex autoderef/autoref cases are skipped to avoid changing ownership or borrow semantics. Suggestions are machine-applicable only when the snippet can be recovered cleanly.

## Test/build signals
Tests should cover owned containers, references, mutable references, deref and reborrow cases, custom `IntoIterator` impls, unsupported adjustment chains, macro spans, and exact suggestion text.
