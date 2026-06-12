# Research: sources/rust/src/tools/rustfmt/tests/source/reorder_modules/disabled_style_edition_2027.rs

## Purpose
This file is a module declaration reordering and version-style sorting fixture; edition- or style-edition-sensitive formatting fixture. It exists as formatter input, so its primary purpose is to preserve a specific source shape for rustfmt regression comparison, not to provide a production library module.

## Important APIs/Data Structures
modules `x86`, `v0s`, `v001`, `x87`, `zyxw`, `A2`, `ZYXW`, `w5s009t`, `u8`, `x86_128`, `_ZYXW`, `ZY_XW`, and 31 more.
Notable fixture features: inline rustfmt directives such as `// rustfmt-style_edition: 2027`, `// rustfmt-reorder_modules: false`.

## Control Flow
The fixture is parsed as a small Rust module, then rustfmt walks top-level item parsing and whitespace normalization while preserving source semantics and selected trivia.

## Dependencies
module declarations `x86`, `v0s`, `v001`, `x87`, `zyxw`, `A2`, `ZYXW`, `w5s009t`, `u8`, `x86_128`, and 33 more.

## Integration Points
Integrated through rustfmt regression tests that load files under `tests/source` and compare formatted output with the corresponding expected target fixture. Inline `// rustfmt-*` comments are consumed by the rustfmt test harness/config parser. Module declarations make this file relevant to multi-file rustfmt traversal tests. This path participates in module-sort ordering coverage.

## Risks
inline rustfmt configuration changes the expected formatter behavior; comment attachment and wrapping can shift item boundaries; module discovery and skip rules can pull in sibling fixture files if invoked as a module tree.

## Test/Build Signals
47 total line(s), 46 nonblank line(s); source ends with newline; 2 inline rustfmt directive(s). Build signal is formatter-regression oriented: run the rustfmt test suite or the specific formatter comparison harness rather than expecting this fixture to compile as an isolated crate.
