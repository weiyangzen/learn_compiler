# Research: sources/rust/src/tools/rustfmt/tests/source/mut_ref.rs

## Purpose
This file is a indentation style fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `mut_ref`; macro invocations `println`.
Notable fixture features: feature gates `mut_ref`; 1 attributes; literal tab indentation.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks macro expansion-shaped token trees while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. The file has no runtime integration surface beyond formatter input/output comparison.

## Risks
tab width and hard-tab settings can affect indentation comparisons; macro bodies may be token trees rather than fully parsed Rust expressions; comment attachment and wrapping can shift item boundaries.

## Test/Build Signals
10 total line(s), 9 nonblank line(s); source ends with newline; tab bytes detected. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
