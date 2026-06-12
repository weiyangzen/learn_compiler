# Research: sources/rust/src/tools/rustfmt/tests/source/issue-3434/lib.rs

## Purpose
This file is a regression fixture for rustfmt issue 3434. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `main`, `foo`, `bar`, `visitor_made_from_same_context`; modules `no_entry`; macro invocations `html`, `not_skip_macro`, `skip_macro`, `skip_macro_mod`, `foo`.
Notable fixture features: 2 attributes.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks closures or closure-like syntax, macro expansion-shaped token trees while preserving source semantics and selected trivia.

## Dependencies
module declarations `no_entry`; may act as a module-root fixture for sibling files in the same listed directory.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Module declarations make this file relevant to multi-file rustfmt traversal tests.

## Risks
macro bodies may be token trees rather than fully parsed Rust expressions; module discovery and skip rules can pull in sibling fixture files if invoked as a module tree.

## Test/Build Signals
57 total line(s), 49 nonblank line(s); source ends with newline. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
