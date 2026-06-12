# Research: sources/rust/src/tools/rustfmt/tests/source/issue-5023.rs

## Purpose
This file is a regression fixture for rustfmt issue 5023. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `main`.
Notable fixture features: inline rustfmt directives such as `// rustfmt-wrap_comments: true`; non-ASCII identifiers, strings, comments, or import names; 2 doc-comment/doc-attribute occurrence(s).

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks closures or closure-like syntax while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser.

## Risks
inline rustfmt configuration changes the expected formatter behavior; comment attachment and wrapping can shift item boundaries; identifier ordering or width calculations can differ for non-ASCII text.

## Test/Build Signals
22 total line(s), 21 nonblank line(s); source ends with newline; 1 inline rustfmt directive(s). Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
