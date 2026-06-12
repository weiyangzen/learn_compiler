# Research: sources/rust/src/tools/rustfmt/tests/source/issue-3434/no_entry.rs

## Purpose
This file is a regression fixture for rustfmt issue 3434. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `foo`, `bar`, `baz`; macro invocations `another_macro`, `skip_macro_mod`, `no_skip_macro`.
Notable fixture features: 1 attributes.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks macro expansion-shaped token trees while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. The file has no runtime integration surface beyond formatter input/output comparison.

## Risks
macro bodies may be token trees rather than fully parsed Rust expressions.

## Test/Build Signals
18 total line(s), 16 nonblank line(s); source ends with newline. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
