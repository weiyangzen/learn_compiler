# Research: sources/rust/src/tools/rustfmt/tests/source/issue-3840/version-two_hard-tabs.rs

## Purpose
This file is a regression fixture for rustfmt issue 3840; edition- or style-edition-sensitive formatting fixture; indentation style fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
type aliases `Ctx`, `Event`; modules `foo`.
Notable fixture features: inline rustfmt directives such as `// rustfmt-hard_tabs: true`, `// rustfmt-style_edition: 2024`; 2 line(s) over 100 columns; max line length 157.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks loop/while/for constructs, impl blocks, generic parameters while preserving source semantics and selected trivia.

## Dependencies
module declarations `foo`.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser. Module declarations make this file relevant to multi-file rustfmt traversal tests.

## Risks
inline rustfmt configuration changes the expected formatter behavior; overflow and wrapping decisions are sensitive to max-width settings; comment attachment and wrapping can shift item boundaries; module discovery and skip rules can pull in sibling fixture files if invoked as a module tree.

## Test/Build Signals
16 total line(s), 14 nonblank line(s); source ends with newline; 2 inline rustfmt directive(s); 2 long line(s) over 100 columns. Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
