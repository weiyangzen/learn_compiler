# Research: sources/rust/src/tools/rustfmt/tests/source/struct_field_doc_comment.rs

## Purpose
This file is a comment and markdown wrapping fixture; struct declaration or struct literal formatting fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
structs `MyTuple`, `MyStruct`.
Notable fixture features: 10 attributes; 8 doc-comment/doc-attribute occurrence(s).

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks top-level item parsing and whitespace normalization while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. The file has no runtime integration surface beyond formatter input/output comparison.

## Risks
comment attachment and wrapping can shift item boundaries.

## Test/Build Signals
72 total line(s), 64 nonblank line(s); source ends with newline. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
