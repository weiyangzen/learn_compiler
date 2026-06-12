# Research: sources/rust/src/tools/rustfmt/tests/source/issue_5735.rs

## Purpose
This file is a regression fixture for rustfmt issue 5735; indentation style fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `find_errors`; structs `A`; macro invocations `vec`.
Notable fixture features: 1 attributes; literal tab indentation.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks macro expansion-shaped token trees while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. The file has no runtime integration surface beyond formatter input/output comparison.

## Risks
tab width and hard-tab settings can affect indentation comparisons; macro bodies may be token trees rather than fully parsed Rust expressions.

## Test/Build Signals
6 total line(s), 6 nonblank line(s); source ends with newline; tab bytes detected. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
