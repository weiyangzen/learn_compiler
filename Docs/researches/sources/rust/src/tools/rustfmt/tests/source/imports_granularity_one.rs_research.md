# Research: sources/rust/src/tools/rustfmt/tests/source/imports_granularity_one.rs

## Purpose
Import-formatting fixture for rustfmt, focused on use-tree ordering, grouping, granularity, and raw identifiers.

## Important APIs/Data Structures
No stable public API is declared; the file is mainly free-form fixture syntax. Rustfmt option markers: `imports_granularity: One`. Conditional forms present: `#[cfg(test)]`. Fixture metrics: 88 lines, 6 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
There is no meaningful runtime control flow; the source is primarily a syntax fixture for rustfmt parsing and rewrite behavior.

## Dependencies
use imports: `b`, `a::ac::{aca, acb}`, `a::{aa::*, ab}`, `a as x`, `b::ba`, `a::{aa, ab}`, `a::aa::aaa`, `a::ab::aba as x`, `a::aa::*`, `a::aa`, plus 20 more; conditional compilation attributes are part of the dependency surface.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `imports_granularity_one.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `imports_granularity: One`. Target/cfg coverage matters because different branches may be selected by the fixture harness or compiler configuration.
