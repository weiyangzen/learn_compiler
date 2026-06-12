# Research: sources/rust-clippy/clippy_lints/src/attrs/inline_always.rs

## Purpose
This file implements the attribute-level check for `INLINE_ALWAYS`, warning on `#[inline(always)]`.

## Important APIs/data structures
`check(cx, span, name, attrs)` receives late context, item span/name, and HIR attributes. It uses `find_attr!` to locate `Inline(InlineAttr::Always, span)`.

## Control flow
The function skips expansion-originated items. If an `#[inline(always)]` attribute is found, it emits a lint at the attribute span naming the affected item.

## Dependencies
It depends on rustc HIR attribute representation, `InlineAttr`, and parent lint `INLINE_ALWAYS`.

## Integration points
Called by the attrs lint module from late item checks where HIR attributes are available.

## Risks
It reports policy only; it does not evaluate whether `inline(always)` might be justified for a particular item.

## Test/build signals
UI tests should cover regular items, macro-expanded items, and precise attribute spans.
