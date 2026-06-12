# Research: sources/rust/src/tools/rustfmt/tests/source/imports/imports-reorder-lines.rs

## Purpose
Import-formatting fixture for rustfmt, focused on use-tree ordering, grouping, granularity, and raw identifiers.

## Important APIs/Data Structures
Declared Rust items: `mod test`. Fixture metrics: 32 lines, 4 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
There is no meaningful runtime control flow; the source is primarily a syntax fixture for rustfmt parsing and rewrite behavior.

## Dependencies
use imports: `std::str`, `std::cmp::{d, c, b, a}`, `std::cmp::{b, e, g, f}`, `std::ddd::aaa`, `std::ddd`, `std::ddd::bbb`, `aaa::bbb`, `aaa`, `aaa::*`, `test::{a as bb, b}`, plus 3 more.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `imports/imports-reorder-lines.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output.
