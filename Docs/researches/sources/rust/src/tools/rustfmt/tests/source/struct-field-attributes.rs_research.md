# Research: sources/rust/src/tools/rustfmt/tests/source/struct-field-attributes.rs

## Purpose
This file is a struct declaration or struct literal formatting fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `do_something`, `main`, `new_foo`; structs `Foo`, `Fields`, `A`; enums `State`.
Notable fixture features: feature gates `struct_field_attributes`; 8 attributes; 2 line(s) over 100 columns; max line length 118; 1 doc-comment/doc-attribute occurrence(s).

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks top-level item parsing and whitespace normalization while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. The file has no runtime integration surface beyond formatter input/output comparison.

## Risks
overflow and wrapping decisions are sensitive to max-width settings; comment attachment and wrapping can shift item boundaries.

## Test/Build Signals
52 total line(s), 42 nonblank line(s); source ends with newline; 2 long line(s) over 100 columns. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
