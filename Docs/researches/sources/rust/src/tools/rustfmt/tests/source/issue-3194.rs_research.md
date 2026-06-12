# Research: sources/rust/src/tools/rustfmt/tests/source/issue-3194.rs

## Purpose
This file is a regression fixture for rustfmt issue 3194. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
modules `m`, `n`, `o`, `with_comments`.
Notable fixture features: trailing whitespace that may be intentional test input.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks where clauses while preserving source semantics and selected trivia.

## Dependencies
module declarations `m`, `n`, `o`, `with_comments`.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Module declarations make this file relevant to multi-file rustfmt traversal tests.

## Risks
trailing whitespace may be a deliberate part of the fixture; comment attachment and wrapping can shift item boundaries; module discovery and skip rules can pull in sibling fixture files if invoked as a module tree.

## Test/Build Signals
13 total line(s), 8 nonblank line(s); source ends with newline. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
