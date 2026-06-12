# Research: sources/rust/src/tools/rustfmt/tests/source/negative-impl.rs

## Purpose
This file is a rustfmt source regression fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
no reusable production API; the file is primarily top-level fixture syntax.
Notable fixture features: 1 line(s) over 100 columns; max line length 127.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks loop/while/for constructs, impl blocks, generic parameters while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. The file has no runtime integration surface beyond formatter input/output comparison.

## Risks
overflow and wrapping decisions are sensitive to max-width settings.

## Test/Build Signals
3 total line(s), 2 nonblank line(s); source ends with newline; 1 long line(s) over 100 columns. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
