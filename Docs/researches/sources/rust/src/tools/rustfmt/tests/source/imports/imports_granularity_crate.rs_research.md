# Research: sources/rust/src/tools/rustfmt/tests/source/imports/imports_granularity_crate.rs

## Purpose
Import-formatting fixture for rustfmt, focused on use-tree ordering, grouping, granularity, and raw identifiers.

## Important APIs/Data Structures
No stable public API is declared; the file is mainly free-form fixture syntax. Rustfmt option markers: `imports_granularity: Crate`. Fixture metrics: 65 lines, 7 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
There is no meaningful runtime control flow; the source is primarily a syntax fixture for rustfmt parsing and rewrite behavior.

## Dependencies
use imports: `a::{c,d,b}`, `a::{d, e, b, a, f}`, `a::{f, g, c}`, `a::b`, `a::c`, `a::d`, `a::{c, d, e}`, `foo::bar`, `foo::{a, b, c}`, `foo::foobar`, plus 21 more.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `imports/imports_granularity_crate.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `imports_granularity: Crate`.
