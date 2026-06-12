# Research: sources/rust/src/tools/rustfmt/tests/source/issue-4036/three.rs

## Purpose
This file is a regression fixture for rustfmt issue 4036; macro definition or macro invocation formatting fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `from`; macro definitions `test`.
Notable fixture features: inline rustfmt directives such as `// rustfmt-format_strings: true`, `// rustfmt-hard_tabs: true`; 1 line(s) over 100 columns; max line length 464.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks macro expansion-shaped token trees while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser.

## Risks
inline rustfmt configuration changes the expected formatter behavior; overflow and wrapping decisions are sensitive to max-width settings; macro bodies may be token trees rather than fully parsed Rust expressions; comment attachment and wrapping can shift item boundaries.

## Test/Build Signals
12 total line(s), 11 nonblank line(s); source ends with newline; 2 inline rustfmt directive(s); 1 long line(s) over 100 columns. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
