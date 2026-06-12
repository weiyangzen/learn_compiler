# Research: sources/rust/src/tools/rustfmt/tests/source/issue-3984.rs

## Purpose
This file is a regression fixture for rustfmt issue 3984; import/use-tree ordering fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
macro invocations `comment`.
Notable fixture features: plain Rust syntax intentionally arranged for formatting comparison.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks macro expansion-shaped token trees while preserving source semantics and selected trivia.

## Dependencies
use imports `a::{item /* comment */}`, `b::{
    a,
    // comment
    item,
}`, `c::item /* comment */`, `d::item`, `std::e::{/* it's a comment! */ bar /* and another */}`, `std::f::{/* it's a comment! */ bar}`, `std::g::{bar /* and another */}`.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. The file has no runtime integration surface beyond formatter input/output comparison.

## Risks
macro bodies may be token trees rather than fully parsed Rust expressions; comment attachment and wrapping can shift item boundaries.

## Test/Build Signals
12 total line(s), 11 nonblank line(s); source ends with newline. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
