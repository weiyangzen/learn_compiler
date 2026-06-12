# Research: sources/rust/src/tools/rustfmt/tests/source/issue-3198.rs

## Purpose
This file is a regression fixture for rustfmt issue 3198. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `foo_one_pre`, `foo_one_post`, `foo_pre`, `foo_post`, `bar_pre`, `bar_post`, `baz_pre`, `baz_post`, `baz_tree_pre`, `baz_tree_post`, `multi_line`, `two_line_comment`, and 1 more.
Notable fixture features: plain Rust syntax intentionally arranged for formatting comparison.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks impl blocks while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. The file has no runtime integration surface beyond formatter input/output comparison.

## Risks
comment attachment and wrapping can shift item boundaries.

## Test/Build Signals
99 total line(s), 87 nonblank line(s); source ends with newline. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
