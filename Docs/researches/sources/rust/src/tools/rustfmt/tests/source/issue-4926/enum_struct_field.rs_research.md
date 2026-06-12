# Research: sources/rust/src/tools/rustfmt/tests/source/issue-4926/enum_struct_field.rs

## Purpose
This file is a regression fixture for rustfmt issue 4926; struct declaration or struct literal formatting fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
functions `f_variant`, `main`; structs `InnerStructA`; enums `SomeEnumNamedD`; macro invocations `matches`, `println`.
Notable fixture features: inline rustfmt directives such as `// rustfmt-struct_field_align_threshold: 30`, `// rustfmt-enum_discrim_align_threshold: 30`, `// rustfmt-imports_layout: HorizontalVertical`; 1 attributes.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks impl blocks, macro expansion-shaped token trees while preserving source semantics and selected trivia.

## Dependencies
no explicit imports or external crates detected.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser.

## Risks
inline rustfmt configuration changes the expected formatter behavior; macro bodies may be token trees rather than fully parsed Rust expressions; comment attachment and wrapping can shift item boundaries.

## Test/Build Signals
35 total line(s), 30 nonblank line(s); source ends with newline; 3 inline rustfmt directive(s). Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
