# Research: sources/rust-clippy/clippy_lints/src/attrs/repr_attributes.rs

## Purpose

`repr_attributes.rs` implements `REPR_PACKED_WITHOUT_ABI`, warning when an item uses `#[repr(packed)]` without explicitly selecting `C` or `Rust` ABI.

## Important APIs/Data Structures

The single entry point is `check(cx, item_span, attrs, msrv)`. It uses rustc HIR `ReprAttr`, `find_attr!`, and the `Msrv` gate for `msrvs::REPR_RUST`.

## Control Flow

`check` extracts the repr list, finds a packed representation, verifies that neither `repr(C)` nor `repr(Rust)` is present, and only emits once the configured MSRV supports explicit `repr(Rust)`. The diagnostic labels the `packed` token and gives help for `#[repr(C, packed)]` or `#[repr(Rust, packed)]`.

## Dependencies

Dependencies are rustc HIR attribute parsing, `LateContext`, `Span`, Clippy diagnostics, MSRV utilities, and the parent lint constant.

## Integration Points

The file is called from the late `Attributes::check_item` path in `attrs/mod.rs`, so it operates on HIR attributes for any item handled by that pass.

## Risks

Risk centers on MSRV-sensitive advice and repr parsing drift. The lint assumes packed without ABI is suspicious but cannot know whether the layout is purely Rust-internal.

## Test/Build Signals

Build signals are compilation against rustc's `ReprAttr` representation. Tests should cover packed alone, packed with `C`, packed with `Rust`, multiple repr attributes, and MSRV behavior below and above `REPR_RUST`.
