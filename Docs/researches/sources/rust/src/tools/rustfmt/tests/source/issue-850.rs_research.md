# Research: sources/rust/src/tools/rustfmt/tests/source/issue-850.rs

## Purpose
This file is a regression fixture for rustfmt issue 850; unsafe syntax formatting fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `x`; constants/statics `unsafe`.
Notable fixture features: plain Rust syntax intentionally arranged for formatting comparison.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks top-level item parsing and whitespace normalization while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. The file has no runtime integration surface beyond formatter input/output comparison.

## Risks
main risk is treating the minimal fixture as production code instead of a formatting regression case.

## Test/Build Signals
1 total line(s), 1 nonblank line(s); source ends with newline. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
