# Research: sources/rust/src/tools/rustfmt/tests/source/issue-6202/long_pat.rs

## Purpose
This file is a regression fixture for rustfmt issue 6202; edition- or style-edition-sensitive formatting fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `check_expr`.
Notable fixture features: inline rustfmt directives such as `// rustfmt-max_width: 120`, `// rustfmt-error_on_line_overflow: true`, `// rustfmt-style_edition: 2027`, `// rustfmt-edition: 2024`; 1 line(s) over 100 columns; max line length 122.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks loop/while/for constructs, closures or closure-like syntax, impl blocks, generic parameters while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser.

## Risks
inline rustfmt configuration changes the expected formatter behavior; overflow and wrapping decisions are sensitive to max-width settings; comment attachment and wrapping can shift item boundaries.

## Test/Build Signals
15 total line(s), 14 nonblank line(s); source ends with newline; 4 inline rustfmt directive(s); 1 long line(s) over 100 columns. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
