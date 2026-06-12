# Research: sources/rust/src/tools/rustfmt/tests/source/issue-4816/lib.rs

## Purpose
This file is a regression fixture for rustfmt issue 4816. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
structs `Foo`, `Bar`, `Lots`, `NamesRHard`, `FooBar`, `FooBarrrrrrrr`; constants/statics `LessThan100ButClose`.
Notable fixture features: feature gates `const_generics_defaults`; 1 attributes; trailing whitespace that may be intentional test input; 2 line(s) over 100 columns; max line length 135.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks generic parameters while preserving source semantics and selected trivia.

## Dependencies
may act as a module-root fixture for sibling files in the same listed directory.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Module declarations make this file relevant to multi-file rustfmt traversal tests.

## Risks
trailing whitespace may be a deliberate part of the fixture; overflow and wrapping decisions are sensitive to max-width settings.

## Test/Build Signals
10 total line(s), 10 nonblank line(s); source ends with newline; 2 long line(s) over 100 columns. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
