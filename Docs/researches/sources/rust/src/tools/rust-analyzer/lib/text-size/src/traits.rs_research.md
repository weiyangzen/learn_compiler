# Research: sources/rust/src/tools/rust-analyzer/lib/text-size/src/traits.rs

## Purpose
This file defines the sealed `TextLen` trait used by `TextSize::of` to compute UTF-8 byte lengths for primitive text-like values.

## Important APIs/Data Structures
`TextLen` is public but sealed through private trait `priv_in_pub::Sealed`. Implementations exist for `&str`, `&String`, and `char`.

## Control Flow
`&str` length converts `usize` to `TextSize` with `try_into().unwrap()`. `&String` delegates to `as_str`. `char` uses `len_utf8` and converts the result to `u32`.

## Dependencies
The file depends on `crate::TextSize` and `std::convert::TryInto`.

## Integration Points
`TextSize::of` uses this trait to offer a small generic API without allowing downstream trait implementations that could make semantics inconsistent.

## Risks
The `&str` impl unwraps conversion to `u32`; strings longer than `u32::MAX` bytes would panic. Sealing prevents custom rope-like types from implementing `TextLen`, so callers must provide their own aggregation methods.

## Test/Build Signals
`tests/constructors.rs` verifies `TextSize::of` for `char`, `&str`, and `&String`, and demonstrates external aggregation through a custom `BadRope::text_len` method.
