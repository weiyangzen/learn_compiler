# Research: sources/rust/src/tools/rustfmt/tests/source/issue_4854.rs

## Purpose
This file is a regression fixture for rustfmt issue 4854. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
structs `Struct`, `Struct2`, `Struct3`, `Struct4`, `Struct5`, `Struct6`, `Struct7`, `Struct8`, `Struct9`, `Struct10`; modules `module`.
Notable fixture features: plain Rust syntax intentionally arranged for formatting comparison.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks top-level item parsing and whitespace normalization while preserving source semantics and selected trivia.

## Dependencies
module declarations `module`.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Module declarations make this file relevant to multi-file rustfmt traversal tests.

## Risks
comment attachment and wrapping can shift item boundaries; module discovery and skip rules can pull in sibling fixture files if invoked as a module tree.

## Test/Build Signals
113 total line(s), 95 nonblank line(s); source ends with newline. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
