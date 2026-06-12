# Research: sources/rust/src/tools/rustfmt/tests/source/string-lit.rs

## Purpose
This file is a rustfmt source regression fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `main`, `issue682`, `issue716`, `issue_1282`; macro invocations `println`.
Notable fixture features: inline rustfmt directives such as `// rustfmt-format_strings: true`; 1 attributes; trailing whitespace that may be intentional test input; non-ASCII identifiers, strings, comments, or import names; 7 line(s) over 100 columns; max line length 224.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks match arms, macro expansion-shaped token trees while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser.

## Risks
inline rustfmt configuration changes the expected formatter behavior; trailing whitespace may be a deliberate part of the fixture; overflow and wrapping decisions are sensitive to max-width settings; macro bodies may be token trees rather than fully parsed Rust expressions; comment attachment and wrapping can shift item boundaries; identifier ordering or width calculations can differ for non-ASCII text.

## Test/Build Signals
61 total line(s), 48 nonblank line(s); source ends with newline; 1 inline rustfmt directive(s); 7 long line(s) over 100 columns. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
