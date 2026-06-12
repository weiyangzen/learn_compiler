# Research: sources/rust/src/tools/rustfmt/tests/source/issue-3987/format_macro_bodies_true.rs

## Purpose
This file is a regression fixture for rustfmt issue 3987; macro definition or macro invocation formatting fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
macro definitions `macros`.
Notable fixture features: inline rustfmt directives such as `// rustfmt-format_macro_bodies: true`.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks macro expansion-shaped token trees while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser.

## Risks
inline rustfmt configuration changes the expected formatter behavior; macro bodies may be token trees rather than fully parsed Rust expressions; comment attachment and wrapping can shift item boundaries.

## Test/Build Signals
26 total line(s), 24 nonblank line(s); source ends with newline; 1 inline rustfmt directive(s). Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
