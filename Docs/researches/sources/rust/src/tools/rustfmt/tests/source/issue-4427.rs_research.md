# Research: sources/rust/src/tools/rustfmt/tests/source/issue-4427.rs

## Purpose
This file is a regression fixture for rustfmt issue 4427. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
constants/statics `A`, `B`, `C`, `D`, `E`, `F`, `G`, `H`, `FOO_BAR`; macro invocations `vec`.
Notable fixture features: trailing whitespace that may be intentional test input; 1 line(s) over 100 columns; max line length 103.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks match arms, macro expansion-shaped token trees while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. The file has no runtime integration surface beyond formatter input/output comparison.

## Risks
trailing whitespace may be a deliberate part of the fixture; overflow and wrapping decisions are sensitive to max-width settings; macro bodies may be token trees rather than fully parsed Rust expressions; comment attachment and wrapping can shift item boundaries.

## Test/Build Signals
31 total line(s), 27 nonblank line(s); source ends with newline; 1 long line(s) over 100 columns. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
