# Research: sources/rust/src/tools/clippy/clippy_lints/src/attrs/inline_always.rs

## Purpose
This helper emits the `INLINE_ALWAYS` lint for `#[inline(always)]` on relevant functions and methods.

## Important APIs/Data Structures
`check(cx, span, name, attrs)` scans rustc HIR `Attribute` values with `find_attr!` for `InlineAttr::Always`.

## Control Flow
The function skips expanded item spans. If an `inline(always)` attribute is present, it emits a diagnostic naming the function or method.

## Dependencies
It depends on the parent lint constant, Clippy diagnostics, rustc HIR inline attribute APIs, late lint context, spans, and symbols.

## Integration Points
`attrs/mod.rs` calls this from the late `Attributes` pass for relevant functions, impl items, and trait items after filtering with `attrs::utils`.

## Risks
The helper trusts the parent to decide relevance. It emits no suggestion, only a warning, because removing or changing inline attributes is policy-sensitive.

## Test/Build Signals
Tests should cover functions, trait methods, impl methods, macro expansions, and irrelevant/panic-only bodies filtered by the parent pass.
