# Research: sources/rust/src/tools/rustfmt/tests/source/issue_6381_style_edition_2027.rs

## Purpose
This file is a regression fixture for rustfmt issue 6381; edition- or style-edition-sensitive formatting fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `my_function_no_wrap_at_exactly_100_characters_wide`, `my_function_wraps_at_at_exactly_101_characters_wide`.
Notable fixture features: inline rustfmt directives such as `// rustfmt-style_edition: 2027`; 1 line(s) over 100 columns; max line length 101.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks generic parameters while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser.

## Risks
inline rustfmt configuration changes the expected formatter behavior; overflow and wrapping decisions are sensitive to max-width settings; comment attachment and wrapping can shift item boundaries.

## Test/Build Signals
11 total line(s), 9 nonblank line(s); source ends with newline; 1 inline rustfmt directive(s); 1 long line(s) over 100 columns. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
