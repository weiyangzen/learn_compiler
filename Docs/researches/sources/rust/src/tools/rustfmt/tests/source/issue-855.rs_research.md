# Research: sources/rust/src/tools/rustfmt/tests/source/issue-855.rs

## Purpose
This file is a regression fixture for rustfmt issue 855. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `main`, `main2`.
Notable fixture features: 2 line(s) over 100 columns; max line length 107.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks match arms, loop/while/for constructs while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. The file has no runtime integration surface beyond formatter input/output comparison.

## Risks
overflow and wrapping decisions are sensitive to max-width settings.

## Test/Build Signals
20 total line(s), 19 nonblank line(s); source ends with newline; 2 long line(s) over 100 columns. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
