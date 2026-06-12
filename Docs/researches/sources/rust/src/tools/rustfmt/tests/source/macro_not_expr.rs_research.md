# Research: sources/rust/src/tools/rustfmt/tests/source/macro_not_expr.rs

## Purpose
This file is a macro definition or macro invocation formatting fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `main`; macro definitions `test`; macro invocations `test`.
Notable fixture features: plain Rust syntax intentionally arranged for formatting comparison.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks macro expansion-shaped token trees while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. The file has no runtime integration surface beyond formatter input/output comparison.

## Risks
macro bodies may be token trees rather than fully parsed Rust expressions.

## Test/Build Signals
7 total line(s), 6 nonblank line(s); source ends with newline. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
