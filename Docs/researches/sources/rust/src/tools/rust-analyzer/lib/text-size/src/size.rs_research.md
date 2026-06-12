# Research: sources/rust/src/tools/rust-analyzer/lib/text-size/src/size.rs

## Purpose
This file implements `TextSize`, a compact UTF-8 byte offset or text length stored as `u32`.

## Important APIs/Data Structures
`TextSize` has private `raw: u32`. Public APIs include `new`, `of`, `checked_add`, `checked_sub`, conversions to/from `u32`, `TryFrom<usize>`, `From<TextSize> for usize`, arithmetic operator impls, assign operators, and `Sum`.

## Control Flow
`TextSize::of` delegates to the sealed `TextLen` trait. Checked arithmetic returns `None` on `u32` overflow/underflow. Unchecked `Add` and `Sub` mirror primitive operations through generated impls for owned and borrowed operands.

## Dependencies
The file depends on `crate::TextLen`, `std::convert::TryFrom`, `TryFromIntError`, formatting, iterator summation, and arithmetic traits.

## Integration Points
`TextSize` is the unit used by `TextRange`, `TextLen`, serde impls, and downstream text APIs that want explicit byte offsets rather than raw integers.

## Risks
Unchecked arithmetic can overflow or underflow with normal Rust integer semantics. `usize -> TextSize` is fallible, while `TextSize -> usize` assumes the crate's non-16-bit target guard.

## Test/Build Signals
Tests cover construction through `TextSize::of`, arithmetic, checked arithmetic, summation, and auto/common traits.
