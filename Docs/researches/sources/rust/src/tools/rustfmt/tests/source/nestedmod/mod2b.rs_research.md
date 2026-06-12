# Research: sources/rust/src/tools/rustfmt/tests/source/nestedmod/mod2b.rs

## Purpose
This file is a rustfmt source regression fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
modules `c`.
Notable fixture features: 1 attributes.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks top-level item parsing and whitespace normalization while preserving source semantics and selected trivia.

## Dependencies
module declarations `c`.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Module declarations make this file relevant to multi-file rustfmt traversal tests.

## Risks
module discovery and skip rules can pull in sibling fixture files if invoked as a module tree.

## Test/Build Signals
3 total line(s), 2 nonblank line(s); source ends with newline; source begins with a blank line. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
