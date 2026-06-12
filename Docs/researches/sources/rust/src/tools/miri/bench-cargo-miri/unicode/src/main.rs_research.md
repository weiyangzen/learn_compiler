# Research: sources/rust/src/tools/miri/bench-cargo-miri/unicode/src/main.rs

## Purpose

This benchmark iterates over valid Unicode scalar values and calls `UnicodeXID::is_xid_continue` for the first 1,500 characters.

## Important APIs and Data Structures

Important APIs are `unicode_xid::UnicodeXID`, `TryFrom<u32> for char`, chained ranges excluding surrogate code points, `Iterator::map`, and `Iterator::take`.

## Control Flow

`all_valid_chars` chains `0..=0xD7FF` and `0xE000..=0x10FFFF`, converts each `u32` to `char`, and returns the iterator. `main` takes 1,500 characters and calls the Unicode XID continuation predicate for each.

## Dependencies

It depends on the `unicode-xid` crate and standard iterator/character conversion APIs.

## Integration Points

The benchmark integrates with cargo-miri's dependency execution path and stresses Unicode table lookup and iterator lowering in Miri.

## Risks

Expanding the iteration count can make the benchmark run much longer. Changing the scalar ranges risks including surrogate values that are not valid Rust `char`s.

## Test and Build Signals

Signals are successful completion without conversion panics and stable runtime under `./miri bench`.
