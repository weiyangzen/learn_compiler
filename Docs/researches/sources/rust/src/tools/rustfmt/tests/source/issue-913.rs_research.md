# Research: sources/rust/src/tools/rustfmt/tests/source/issue-913.rs

## Purpose
This file is a regression fixture for rustfmt issue 913. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `test`; modules `client`.
Notable fixture features: trailing whitespace that may be intentional test input; 1 line(s) over 100 columns; max line length 101.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks match arms, impl blocks, generic parameters while preserving source semantics and selected trivia.

## Dependencies
module declarations `client`.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Module declarations make this file relevant to multi-file rustfmt traversal tests.

## Risks
trailing whitespace may be a deliberate part of the fixture; overflow and wrapping decisions are sensitive to max-width settings; comment attachment and wrapping can shift item boundaries; module discovery and skip rules can pull in sibling fixture files if invoked as a module tree.

## Test/Build Signals
20 total line(s), 19 nonblank line(s); source ends with newline; 1 long line(s) over 100 columns. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
