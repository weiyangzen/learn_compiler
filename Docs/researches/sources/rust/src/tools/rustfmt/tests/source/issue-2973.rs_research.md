# Research: sources/rust/src/tools/rustfmt/tests/source/issue-2973.rs

## Purpose
This file is a regression fixture for rustfmt issue 2973. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
modules `test`; macro invocations `summary_test`, `foo`.
Notable fixture features: 1 attributes.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks macro expansion-shaped token trees while preserving source semantics and selected trivia.

## Dependencies
module declarations `test`.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Module declarations make this file relevant to multi-file rustfmt traversal tests.

## Risks
macro bodies may be token trees rather than fully parsed Rust expressions; module discovery and skip rules can pull in sibling fixture files if invoked as a module tree.

## Test/Build Signals
158 total line(s), 131 nonblank line(s); source ends with newline. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
