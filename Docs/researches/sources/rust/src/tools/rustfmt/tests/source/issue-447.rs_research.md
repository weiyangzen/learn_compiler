# Research: sources/rust/src/tools/rustfmt/tests/source/issue-447.rs

## Purpose
This file is a regression fixture for rustfmt issue 447; indentation style fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `main`.
Notable fixture features: inline rustfmt directives such as `// rustfmt-normalize_comments: true`; literal tab indentation; trailing whitespace that may be intentional test input.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks if/else branches while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser.

## Risks
inline rustfmt configuration changes the expected formatter behavior; tab width and hard-tab settings can affect indentation comparisons; trailing whitespace may be a deliberate part of the fixture; comment attachment and wrapping can shift item boundaries.

## Test/Build Signals
39 total line(s), 29 nonblank line(s); source ends with newline; 1 inline rustfmt directive(s); tab bytes detected. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
