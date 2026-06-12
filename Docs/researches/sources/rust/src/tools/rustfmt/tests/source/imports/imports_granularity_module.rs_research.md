# Research: sources/rust/src/tools/rustfmt/tests/source/imports/imports_granularity_module.rs

## Purpose
Import-formatting fixture for rustfmt, focused on use-tree ordering, grouping, granularity, and raw identifiers.

## Important APIs/Data Structures
No stable public API is declared; the file is mainly free-form fixture syntax. Rustfmt option markers: `imports_granularity: Module`. Conditional forms present: `#[cfg(test)]`. Fixture metrics: 52 lines, 6 comment/doc lines, 0 macro-call occurrences detected.

## Control Flow
There is no meaningful runtime control flow; the source is primarily a syntax fixture for rustfmt parsing and rewrite behavior.

## Dependencies
use imports: `a::{b::c, d::e}`, `a::{f, g::{h, i}}`, `a::{j::{self, k::{self, l}, m}, n::{o::p, q}}`, `a::{r::s, t}`, `b::{c::d, self}`, `foo::{a::b, c::d}`, `foo::e`, `b::{f::g, h::{i, j} /* After b::h group */}`, `b::e`, `b::{/* Before b::l group */ l::{self, m, n::o, p::*}, q}`, plus 7 more; conditional compilation attributes are part of the dependency surface.

## Integration Points
Integrated by the rustfmt test corpus as source fixture `imports/imports_granularity_module.rs`.

## Risks
comment placement and exact text are often the assertion surface.

## Test/Build Signals
This file is a rustfmt source fixture; its primary build signal is successful parsing/formatting and comparison against the corresponding expected target output. Embedded rustfmt config directives: `imports_granularity: Module`. Target/cfg coverage matters because different branches may be selected by the fixture harness or compiler configuration.
