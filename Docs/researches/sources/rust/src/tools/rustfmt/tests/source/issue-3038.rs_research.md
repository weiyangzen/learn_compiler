# Research: sources/rust/src/tools/rustfmt/tests/source/issue-3038.rs

## Purpose
This file is a regression fixture for rustfmt issue 3038. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `func`; macro invocations `local_name`.
Notable fixture features: 2 line(s) over 100 columns; max line length 109.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks closures or closure-like syntax, impl blocks, macro expansion-shaped token trees while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. The file has no runtime integration surface beyond formatter input/output comparison.

## Risks
overflow and wrapping decisions are sensitive to max-width settings; macro bodies may be token trees rather than fully parsed Rust expressions.

## Test/Build Signals
20 total line(s), 19 nonblank line(s); source ends with newline; 2 long line(s) over 100 columns. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
