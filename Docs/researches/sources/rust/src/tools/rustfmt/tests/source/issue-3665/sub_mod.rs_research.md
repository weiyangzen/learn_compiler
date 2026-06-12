# Research: sources/rust/src/tools/rustfmt/tests/source/issue-3665/sub_mod.rs

## Purpose
This file is a regression fixture for rustfmt issue 3665. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `foo`, `bar`, `baz`.
Notable fixture features: 4 attributes.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks top-level item parsing and whitespace normalization while preserving source semantics and selected trivia.

## Dependencies
may act as a module-root fixture for sibling files in the same listed directory.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. The file has no runtime integration surface beyond formatter input/output comparison.

## Risks
main risk is treating the minimal fixture as production code instead of a formatting regression case.

## Test/Build Signals
14 total line(s), 12 nonblank line(s); source ends with newline. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
