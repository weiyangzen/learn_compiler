# Research: sources/rust/src/tools/rustfmt/tests/source/issue-5238/markdown_header_wrap_comments_false.rs

## Purpose
This file is a regression fixture for rustfmt issue 5238; comment and markdown wrapping fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `not_documented_with_markdown_header`, `documented_with_markdown_header`.
Notable fixture features: inline rustfmt directives such as `// rustfmt-wrap_comments: false`; 4 line(s) over 100 columns; max line length 132; 2 doc-comment/doc-attribute occurrence(s).

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks top-level item parsing and whitespace normalization while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser.

## Risks
inline rustfmt configuration changes the expected formatter behavior; overflow and wrapping decisions are sensitive to max-width settings; comment attachment and wrapping can shift item boundaries.

## Test/Build Signals
11 total line(s), 9 nonblank line(s); source ends with newline; 1 inline rustfmt directive(s); 4 long line(s) over 100 columns. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
