# Research: sources/rust/src/tools/clippy/clippy_lints/src/attrs/repr_attributes.rs

## Purpose
This helper implements `REPR_PACKED_WITHOUT_ABI`, warning when `#[repr(packed)]` is used without an explicit ABI qualifier.

## Important APIs/Data Structures
`check(cx, item_span, attrs, msrv)` scans HIR attributes for `Repr` entries and looks for `ReprAttr::ReprPacked`, `ReprC`, or `ReprRust`.

## Control Flow
When a packed representation is present without `C` or `Rust`, and MSRV supports explicit `repr(Rust)`, it emits a diagnostic on the item span, warns about unstable ABI assumptions, suggests `repr(C, packed)` or `repr(Rust, packed)`, and labels the packed span.

## Dependencies
It depends on rustc HIR repr attributes, Clippy diagnostics, MSRV helpers, late lint context, spans, and the parent lint constant.

## Integration Points
The late `Attributes` pass calls this for HIR items.

## Risks
The lint is gated by MSRV and should not suggest syntax unavailable to the target. It relies on rustc's parsed representation attributes rather than source text.

## Test/Build Signals
Tests should cover `repr(packed)`, `repr(C, packed)`, `repr(Rust, packed)`, multiple repr attributes, and MSRV behavior.
