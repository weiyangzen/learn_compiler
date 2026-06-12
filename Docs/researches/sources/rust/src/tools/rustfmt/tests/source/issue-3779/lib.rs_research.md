# Research: sources/rust/src/tools/rustfmt/tests/source/issue-3779/lib.rs

## Purpose
This file is a regression fixture for rustfmt issue 3779. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `foo`; modules `ice`; macro invocations `println`.
Notable fixture features: inline rustfmt directives such as `// rustfmt-unstable: true`, `// rustfmt-config: issue-3779.toml`; 1 attributes.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks macro expansion-shaped token trees while preserving source semantics and selected trivia.

## Dependencies
module declarations `ice`; may act as a module-root fixture for sibling files in the same listed directory.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser. Module declarations make this file relevant to multi-file rustfmt traversal tests.

## Risks
inline rustfmt configuration changes the expected formatter behavior; macro bodies may be token trees rather than fully parsed Rust expressions; comment attachment and wrapping can shift item boundaries; module discovery and skip rules can pull in sibling fixture files if invoked as a module tree.

## Test/Build Signals
9 total line(s), 7 nonblank line(s); source ends with newline; 2 inline rustfmt directive(s). Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
