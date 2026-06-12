# Research: sources/rust/src/tools/rustfmt/tests/source/long-match-arms-brace-newline.rs

## Purpose
This file is a match expression and arm layout fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `main`.
Notable fixture features: inline rustfmt directives such as `// rustfmt-format_strings: true`, `// rustfmt-max_width: 80`, `// rustfmt-control_brace_style: AlwaysNextLine`.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks match arms while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser.

## Risks
inline rustfmt configuration changes the expected formatter behavior; comment attachment and wrapping can shift item boundaries.

## Test/Build Signals
15 total line(s), 14 nonblank line(s); source ends with newline; 3 inline rustfmt directive(s). Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
