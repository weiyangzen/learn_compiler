# Research: sources/rust/src/tools/rustfmt/tests/source/lazy_staic_before_2027.rs

## Purpose
This file is a unsafe syntax formatting fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
constants/statics `ref`; macro invocations `lazy_static::lazy_static`.
Notable fixture features: plain Rust syntax intentionally arranged for formatting comparison.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks macro expansion-shaped token trees, generic parameters while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. The file has no runtime integration surface beyond formatter input/output comparison.

## Risks
macro bodies may be token trees rather than fully parsed Rust expressions; comment attachment and wrapping can shift item boundaries.

## Test/Build Signals
43 total line(s), 38 nonblank line(s); source ends with newline. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
