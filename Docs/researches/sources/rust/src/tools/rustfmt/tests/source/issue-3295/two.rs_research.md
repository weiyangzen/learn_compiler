# Research: sources/rust/src/tools/rustfmt/tests/source/issue-3295/two.rs

## Purpose
This file is a regression fixture for rustfmt issue 3295; edition- or style-edition-sensitive formatting fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `the_test`; enums `TestEnum`.
Notable fixture features: inline rustfmt directives such as `// rustfmt-style_edition: 2024`; trailing whitespace that may be intentional test input; 1 line(s) over 100 columns; max line length 135.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks match arms while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser.

## Risks
inline rustfmt configuration changes the expected formatter behavior; trailing whitespace may be a deliberate part of the fixture; overflow and wrapping decisions are sensitive to max-width settings; comment attachment and wrapping can shift item boundaries.

## Test/Build Signals
13 total line(s), 11 nonblank line(s); source ends with newline; 1 inline rustfmt directive(s); 1 long line(s) over 100 columns. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
