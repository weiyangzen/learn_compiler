# Research: sources/rust/src/tools/rustfmt/tests/source/issue-5852/horizontal_vertical.rs

## Purpose
This file is a regression fixture for rustfmt issue 5852; import/use-tree ordering fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
no reusable production API; the file is primarily top-level fixture syntax.
Notable fixture features: inline rustfmt directives such as `// rustfmt-imports_layout: HorizontalVertical`.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks top-level item parsing and whitespace normalization while preserving source semantics and selected trivia.

## Dependencies
use imports `std::{
    fs,
    // (temporarily commented, we'll need this again in a second) io,
}`, `foo::{
    self // this is important
}`, `foo :: bar`, `foo::{bar}`, `foo::{
    bar
    // abc
}`, `foo::{
    bar,
    // abc
}`, `foo::{
    // 345
    bar
}`, `foo::{
    self
    // abc
}`, `foo::{
    self,
    // abc
}`, `foo::{
    // 345
    self
}`, and 11 more.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser.

## Risks
inline rustfmt configuration changes the expected formatter behavior; comment attachment and wrapping can shift item boundaries.

## Test/Build Signals
106 total line(s), 85 nonblank line(s); source ends with newline; 1 inline rustfmt directive(s). Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
