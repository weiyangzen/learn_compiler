# Research: sources/rust/src/tools/rustfmt/tests/source/issue-3665/lib.rs

## Purpose
This file is a regression fixture for rustfmt issue 3665. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `main`, `doesnt_mater`, `more`, `foo`, `bar`; structs `S`, `B`; modules `sub_mod`.
Notable fixture features: 8 attributes.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks where clauses while preserving source semantics and selected trivia.

## Dependencies
module declarations `sub_mod`; may act as a module-root fixture for sibling files in the same listed directory.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Module declarations make this file relevant to multi-file rustfmt traversal tests.

## Risks
module discovery and skip rules can pull in sibling fixture files if invoked as a module tree.

## Test/Build Signals
33 total line(s), 26 nonblank line(s); source ends with newline. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
