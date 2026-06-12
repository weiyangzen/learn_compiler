# Research: sources/rust/src/tools/rustfmt/tests/source/issue-2995.rs

## Purpose
This file is a regression fixture for rustfmt issue 2995. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `issue_2995`.
Notable fixture features: trailing whitespace that may be intentional test input; non-ASCII identifiers, strings, comments, or import names.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks top-level item parsing and whitespace normalization while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. The file has no runtime integration surface beyond formatter input/output comparison.

## Risks
trailing whitespace may be a deliberate part of the fixture; comment attachment and wrapping can shift item boundaries; identifier ordering or width calculations can differ for non-ASCII text.

## Test/Build Signals
15 total line(s), 13 nonblank line(s); source ends with newline. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
