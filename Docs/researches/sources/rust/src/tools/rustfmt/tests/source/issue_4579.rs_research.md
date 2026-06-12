# Research: sources/rust/src/tools/rustfmt/tests/source/issue_4579.rs

## Purpose
This file is a regression fixture for rustfmt issue 4579; macro definition or macro invocation formatting fixture; indentation style fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `main_fs`; macro definitions `main`.
Notable fixture features: inline rustfmt directives such as `// rustfmt-hard_tabs: true`; 3 attributes; literal tab indentation.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks macro expansion-shaped token trees while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser.

## Risks
inline rustfmt configuration changes the expected formatter behavior; tab width and hard-tab settings can affect indentation comparisons; macro bodies may be token trees rather than fully parsed Rust expressions; comment attachment and wrapping can shift item boundaries.

## Test/Build Signals
15 total line(s), 14 nonblank line(s); source ends with newline; 1 inline rustfmt directive(s); tab bytes detected. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
