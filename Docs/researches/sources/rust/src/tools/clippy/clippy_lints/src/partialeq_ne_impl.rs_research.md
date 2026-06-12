# Research: sources/rust/src/tools/clippy/clippy_lints/src/partialeq_ne_impl.rs

## Purpose

Warns on manual implementations of `PartialEq::ne`, whose default implementation should normally be used.

## Important APIs/Data Structures

`PartialEqNeImpl` is a late lint pass. `check_item` inspects impl items for implementations of the `PartialEq` lang item and looks for an item named `ne`.

## Control Flow

The pass filters to trait impls, skips automatically derived impls, verifies the implemented trait is the language `eq_trait`, then emits PARTIALEQ_NE_IMPL on each `ne` impl item.

## Dependencies

Depends on rustc HIR impl items, lang item lookup, derived-impl detection, symbol `ne`, and diagnostics.

## Integration Points

Standalone late pass. It relies on semantic trait resolution rather than matching a textual path.

## Risks

Only explicit impl items named `ne` inside `PartialEq` impls are flagged. Derived impls are ignored.

## Test/Build Signals

Signals include UI tests for manual `ne`, derived `PartialEq`, unrelated `ne` methods, and qualified trait paths.
