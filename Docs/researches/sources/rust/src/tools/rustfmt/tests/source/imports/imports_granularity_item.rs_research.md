# Research: sources/rust/src/tools/rustfmt/tests/source/imports/imports_granularity_item.rs

## Purpose
Import-formatting fixture for rustfmt, focused on use-tree ordering, grouping, granularity, and raw identifiers.

## Important APIs/Data Structures
No stable public API is declared; the file is mainly free-form fixture syntax. Rustfmt option markers: `imports_granularity: Item`. Fixture metrics: 34 lines, 4 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
There is no meaningful runtime control flow; the source is primarily a syntax fixture for rustfmt parsing and rewrite behavior.

## Dependencies
use imports: `a::{b, c, d}`, `a::{f::g, h::{i, j}}`, `a::{l::{self, m, n::o, p::*}}`, `a::q::{self}`, `b::{f::g, h::{i, j} /* After b::h group */}`, `b::e`, `b::{/* Before b::l group */ l::{self, m, n::o, p::*}, q}`, `b::d`, `b::q::{self /* After b::q::self */}`, `b::t::{/* Before b::t::self */ self}`, plus 1 more.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `imports/imports_granularity_item.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `imports_granularity: Item`.
